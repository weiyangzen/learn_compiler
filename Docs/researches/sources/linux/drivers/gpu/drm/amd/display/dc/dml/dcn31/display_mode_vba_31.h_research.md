# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.h

## Purpose

This header exposes the DCN 3.1 Display Mode Library VBA entry points used by the AMD display driver to recalculate mode state, run full mode support and system configuration evaluation, and compute writeback DISPCLK requirements. It is a declaration-only API boundary for the DCN31 VBA implementation.

## Important APIs/data structures

- `dml31_recalculate(struct display_mode_lib *mode_lib)` recalculates derived DML/VBA state stored in the caller-provided `display_mode_lib`.
- `dml31_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)` runs the full mode support and system configuration pass for DCN31.
- `dml31_CalculateWriteBackDISPCLK(...)` returns a `double` clock requirement for a writeback path from pixel format, pixel clock, scale ratios, tap counts, source/destination widths, horizontal total, and line buffer size.
- The header relies on externally defined types: `struct display_mode_lib` and `enum source_format_class`.

## Control flow

The file has no executable control flow. It is included by implementation or integration code that owns a populated `display_mode_lib`, then calls the declared DCN31 VBA routines as part of display validation or bandwidth/mode programming. The writeback helper is a pure calculation-style API returning the required DISPCLK value to its caller.

## Dependencies

The header does not include the definitions for `display_mode_lib` or `source_format_class`; users must include the broader DML headers that define them before or alongside this file. Its include guard is `__DML31_DISPLAY_MODE_VBA_H__`, preventing duplicate declarations.

## Integration points

This is a DCN31-specific bridge from generic DML users into the DCN31 VBA calculation implementation. Callers are expected to pass an initialized DML context whose SoC, IP, pipe, and VBA fields are already consistent with the display configuration being evaluated. The writeback API integrates with writeback validation paths that need to compare calculated DISPCLK demand against clock limits.

## Risks

- Because the header does not include the defining DML headers, include order matters unless callers already have the required type declarations in scope.
- The APIs mutate or read a large `display_mode_lib` object, so stale or partially initialized context can produce invalid validation results.
- `dml31_CalculateWriteBackDISPCLK` takes many scalar parameters of mixed integer and floating-point types; argument ordering mistakes are easy and can silently change clock calculations.

## Test/build signals

Build coverage should catch missing type visibility, signature drift, and include guard problems. Functional confidence comes from DML validation tests or display mode validation paths that exercise DCN31 recalculation, full mode support evaluation, and writeback clock calculations across formats, scaling ratios, and line buffer sizes.
