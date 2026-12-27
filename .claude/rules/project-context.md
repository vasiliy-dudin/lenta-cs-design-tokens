---
description: Core project context — what this project is, the token pipeline, and what not to touch
---

# Project Context — Lenta CS Admin Design Tokens

## What This Project Is

A repository of design tokens stored as JSON. `dist/tokens.json` is the single source of truth for the entire **Lenta Omni Support Admin** design system, covering both Figma and the frontend.

This repo holds no application code of its own — it holds token data plus a couple of small Node.js scripts that build/derive files from that data.

## Token Pipeline

```
m3-palette.config.yaml            (Material 3 palette generator settings)
        │
        ▼  scripts/m3-palette/ (npm run _build-m3)
        ▼
src/1-schemes-m3.generated.json, src/5-colors-m3.generated.json   (generated — M3 roles in Theme.schemes, palettes in Basic.colors-m3)
        +
src/<N>-<name>.json              (hand-edited sources; all src/*.json merge in numeric-prefix order)
        │
        ▼  scripts/merge-tokens.js (deep merge, plain Node, no deps)
        ▼
dist/tokens.json                  (generated — the single source of truth)
        │
        ▼  Computed Variables Figma plugin (external project, see below)
        ▼
Figma Variables  ──────────────────────────────►  Frontend (Vuetify)
        │
        ▼  scripts/vuetify-theme/
        ▼
dist/vuetify-theme.json (alternate path: resolves dist/tokens.json directly, without Figma)
```

- `dist/tokens.json` is a **build artifact**. Never hand-edit it without also updating the matching file in `src/`, or the next merge run will silently overwrite your change.
- Run `npm run build` after editing any `src/*.json` file or the generator config; it runs the whole chain (`_build-m3` → `_merge-tokens` → `_build-theme`). The `_`-prefixed scripts are the individual steps.
- **File numbering sets group order.** Deep merge places a group where the earliest file first defines it, so the `src/` layout is deliberate: `1-schemes-m3.generated` (generated roles, making `schemes` the first `Theme` group) → `2-schemes-custom` (`background`, `surface-variant`, `surface-light` and their `on-` pairs) → `3-semantic` (rest of `Theme`) → `4-basic` (spacing, breakpoints, typography) → `5-colors-m3.generated` (generated palettes) → `6-colors-m2` → `7-frontend-colors` (colours added by the frontend developer, appended to the end of `Theme.schemes`). Keep this in mind when adding or renumbering files.
- **Frontend colours** (`baseLayout`, `defaultIcon`, `section-subtitle` and others) are ordinary `Theme.schemes` roles, used in design too: they live in `src/7-frontend-colors.json`, never in a separate group, and never in `extra` of `vuetify-theme.config.js` (which stays empty).
- M3 palettes and roles come from the generator, including the extended `default` (borrows the `neutral` palette), `info`, `success`, `warning`. Hand-written aliases to palette tones: `background`, `surface-variant`, `surface-light` and their `on-` pairs. The four `surface-*` ones are temporary tones, to be replaced. The value of `default` is overridden in `2-schemes-custom`: it is `on-surface` × `high-emphasis-opacity`, the text colour of a Vuetify component without `color`.
- Dark `background` is `{colors-m3.secondary-5}`, slightly lighter than the Dark `surface` (~tone 4 in SPEC_2025): no tinted palette tone is darker, and darkening it with `darken()` was rejected — accepted as is for now.
- "Collections" = top-level keys in the JSON (e.g. `"Semantic"`, `"Components/Colors"`). They map 1:1 to Figma Variable Collections.

## Token Format

- Multi-tier architecture: `Base` → `Semantic` → `Components`. Because Figma Variable Collections can't nest, `Components` is split into two top-level collections: `Components/Colors` and `Components/Size`.
- Values may use a non-standard expression syntax that the Computed Variables plugin evaluates:
  - Aliases: `{group.key}` — written **without** the collection name (e.g. `{input.filled.bg-default}`, not `{Components/Colors.input.filled.bg-default}`). Aliases resolve by bare path across the whole merged token tree, so a bare key must stay unique across collections or the reference becomes ambiguous.
  - Math: `{spacing.base} * 2`
  - Color modifier functions: `alpha()`, `darken()`, `lighten()`, `saturate()`, `desaturate()`, `hueShift()`
  - Color formats: hex, rgb/rgba, oklch
  - Multi-mode values: `$value` may be a scalar (applies to all modes) or a record keyed by mode name, e.g. `{ "Light": "...", "Dark": "..." }`
  - A token name prefixed with `_` is excluded from Figma Variable creation but stays resolvable as a dependency for other tokens.
- Content is currently a mix of Material Design 3 tokens (August 2025 version) and Vuetify-specific tokens; these will be unified in a future iteration.

## What NOT to Touch Without Asking

- `dist/tokens.json` — it's generated; edit the corresponding `src/*.json` instead and re-run `npm run build`.
- Top-level collection names (e.g. renaming `"Semantic"`) — bare-path aliases resolve across the entire merged tree, so a rename can silently break references in other collections/files.
- `src/1-schemes-m3.generated.json`, `src/5-colors-m3.generated.json` — generated; change `m3-palette.config.yaml` and re-run `npm run build`.
- `scripts/m3-palette/roleOrder.ts` — the role order template must list exactly the roles the generator emits; adding or removing a role elsewhere without updating it fails the build on purpose.
- `scripts/merge-tokens.js` — small and load-bearing; changing its merge semantics changes how every `src/*.json` file combines.
- Anything under `scripts/vuetify-theme/core/` — this is a copied snapshot of the resolver logic from the external plugin (see below), kept in sync manually. Don't "fix" it locally without checking the upstream plugin first, or the two will drift apart silently.

## Related External Project

The [Computed Variables](https://github.com/vasiliy-dudin/figma-computed-variables) Figma plugin is the actual consumer of `tokens.json` for the Figma side of the pipeline, and is the origin of the expression language described above (aliases, math, color modifiers, oklch, multi-mode values). Its resolver core (`src/core/`) is Figma-API-independent and was copied (not linked) into `scripts/vuetify-theme/core/` to resolve tokens for the Vuetify-theme generator without going through Figma. Treat the plugin's repo as authoritative for resolution semantics — when in doubt about how an expression should evaluate, check there.
