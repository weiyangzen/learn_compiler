# Research: sources/linux/drivers/gpu/drm/radeon/clearstate_ci.h

## Purpose

`clearstate_ci.h` provides static CIK/CI clear-state data for Radeon graphics context registers. It supplies a chip-specific table of default context values in the generic clear-state format used by the driver.

## Important APIs/Data Structures

- `ci_SECT_CONTEXT_def_1` through `ci_SECT_CONTEXT_def_7` are static `unsigned int` arrays containing context-register values and explicit `HOLE` placeholders.
- `ci_SECT_CONTEXT_defs` maps each array to a starting register index and register count. The extents cover discontinuous CIK context-register ranges such as `0x0000a000`, `0x0000a0d6`, `0x0000a1f5`, `0x0000a200`, and later ranges.
- `ci_cs_data` is the top-level `struct cs_section_def` array. It contains only a `SECT_CONTEXT` section and terminates with `{ NULL, SECT_NONE }`.

## Control Flow

There is no executable control flow. A clear-state consumer iterates `ci_cs_data`, selects the context section, then walks `ci_SECT_CONTEXT_defs` until the null extent. It emits `reg_count` values from each extent starting at the corresponding `reg_index`.

## Dependencies

The header includes `clearstate_defs.h` for the section and extent structures. It uses plain `unsigned int` arrays rather than `u32`, reducing type dependencies compared with some sibling clear-state headers. The actual values depend on CIK/CI graphics context register layout.

## Integration Points

The table integrates with CIK graphics setup and preamble/clear-state handling. Common clear-state loader code can use the generic `cs_section_def` and `cs_extent_def` shape without knowing the individual CI register arrays. This file is the CI-specific counterpart to Cayman and Evergreen clear-state tables.

## Risks

The data is dense and hardware-specific; register-count or base-index mistakes can shift subsequent values into the wrong registers. The table exposes only `SECT_CONTEXT`, so callers expecting `SECT_CLEAR` or `SECT_CTRLCONST` sections must handle their absence. Header-level `static const` arrays create a separate copy in each including translation unit. The file is generated-style data with little type-level protection against stale register layouts.

## Test/Build Signals

Build validation requires the clear-state structure definitions from `clearstate_defs.h`. Runtime validation is indirect through successful CI graphics context setup, clear-state execution, stable command submission, and absence of CIK-specific render-state corruption or GPU faults after preamble/state initialization.
