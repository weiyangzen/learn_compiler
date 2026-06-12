# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_mode_vba_21.h

## Purpose
This header declares the public DCN 2.1 VBA entry points implemented by `display_mode_vba_21.c`. It is the narrow interface that lets the surrounding display mode library invoke DCN 2.1 mode validation and selected-mode recalculation without exposing the large set of static helper formulas in the C file.

## Important APIs/Data Structures
- Include guard: `__DML21_DISPLAY_MODE_VBA_H__`.
- `void dml21_recalculate(struct display_mode_lib *mode_lib);`: recalculates clocks, pipe configuration, prefetch scheduling, watermarks, and timing outputs for the already selected DCN 2.1 mode state.
- `void dml21_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`: performs the full DCN 2.1 mode-support search and writes the selected voltage/system configuration back into `mode_lib->vba`.
- `struct display_mode_lib`: only referenced by pointer here. The structure definition is supplied by the broader DML headers included before or alongside this header.

## Control Flow
The header has no runtime control flow. Its role is compile-time declaration. Callers include it, then invoke one of the two functions with an initialized `struct display_mode_lib`.

The intended flow is split by purpose: use `dml21_ModeSupportAndSystemConfigurationFull()` when a full validation/search is needed, and use `dml21_recalculate()` when the selected mode already exists and derived values need to be refreshed.

## Dependencies
- Depends on a visible declaration of `struct display_mode_lib` from the DML include stack. This header does not include `display_mode_lib.h` itself, so include order matters unless another included header has already declared the struct.
- The definitions are in `display_mode_vba_21.c`.
- The functions depend semantically on the `mode_lib->vba` state layout, but this header deliberately does not expose that state.

## Integration Points
- This header is the external integration point for DCN 2.1-specific VBA logic.
- Other DML/DCN code can select these functions for DCN 2.1 hardware generation while keeping helper routines private to the implementation file.
- Both functions mutate the supplied `mode_lib` object in place, so callers integrate by preparing input fields in `mode_lib->vba` and then reading selected validation, clock, topology, prefetch, and watermark outputs from the same object.

## Risks
- Because the header does not include the definition or forward declaration for `struct display_mode_lib`, consumers must include the correct DML header first. Changing include order can produce prototype visibility failures.
- Signature changes would ripple into every DCN 2.1 DML caller and must stay synchronized with the implementation.
- The interface exposes mutable in-place operations with no return code. Callers must inspect fields inside `mode_lib->vba`, such as validation status and selected voltage level, rather than relying on a direct function result.
- The include guard suffix comment uses `_DML21_DISPLAY_MODE_VBA_H_`, which does not exactly match the guard macro. This is harmless to compilation but can mislead mechanical audits.

## Test/Build Signals
- Compile signal: any caller that includes this header without a visible `struct display_mode_lib` declaration will fail at build time.
- Link signal: successful builds must resolve `dml21_recalculate` and `dml21_ModeSupportAndSystemConfigurationFull` from `display_mode_vba_21.c`.
- Behavioral signal: DCN 2.1 validation paths should populate the same selected clocks, DPP/ODM/DSC state, output BPP, prefetch support, immediate flip support, and watermarks expected from the implementation.
- Header-only changes have no standalone runtime tests; validation comes from building the AMD display mode library and running mode-validation coverage that exercises both declared entry points.
