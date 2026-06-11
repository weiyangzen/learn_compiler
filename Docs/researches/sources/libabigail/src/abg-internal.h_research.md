# Research: sources/libabigail/src/abg-internal.h

Source group: `group-004736-c1ed4c7f6add`
Grouped report: `Docs/researches/groups/group-004736-c1ed4c7f6add_research.md`

## `sources/libabigail/src/abg-internal.h`
- Purpose: internal visibility-control header for exported vs hidden symbols.
- Important symbols/configuration:
  - `ABG_HIDDEN`, `ABG_EXPORTED`.
  - `ABG_BEGIN_EXPORT_DECLARATIONS`, `ABG_END_EXPORT_DECLARATIONS` use GCC visibility pragmas when `HAS_GCC_VISIBILITY_ATTRIBUTE` is defined.
- Dependencies: `config.h` provides the feature-test macro.
- Integration role: wraps public API includes throughout the codebase so libabigail can hide internal implementation symbols at ELF link level.
- Risks: behavior is entirely build-config dependent; when the visibility attribute is unavailable, all macros collapse to no-ops.
- Study notes: small file, but important for ABI surface control and for understanding why public headers are bracketed by export pragmas elsewhere in this subset.
