# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_mode_vba_30.h

## Purpose

`display_mode_vba_30.h` is the public DCN30 Display Mode Library VBA interface for the implementation in `display_mode_vba_30.c`. It declares the functions that other DML/DC code can call for DCN 3.0 mode recalculation, full mode-support evaluation, writeback DISPCLK calculation, and source-format byte/block sizing.

The header is intentionally small. It does not define data structures of its own; instead it exposes a DCN30-specific calculation surface over shared DML/DC types.

## Important APIs/Data Structures

- `void dml30_recalculate(struct display_mode_lib *mode_lib)`: recalculates selected DCN30 display-mode outputs using the state stored in `mode_lib`.
- `void dml30_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)`: performs the full DCN30 mode-support and SoC/resource-configuration pass.
- `double dml30_CalculateWriteBackDISPCLK(...)`: computes the DISPCLK requirement for writeback from writeback pixel format, pixel clock, scaling ratios/taps, source/destination dimensions, total horizontal pixels, and writeback line-buffer size.
- `void dml30_CalculateBytePerPixelAnd256BBlockSizes(...)`: maps source pixel format and surface tiling to luma/chroma bytes-per-pixel, DET bytes-per-pixel, and 256-byte block height/width outputs.

The declarations depend on externally defined shared types:

- `struct display_mode_lib`
- `enum source_format_class`
- `enum dm_swizzle_mode`

The header itself only provides prototypes and an include guard, `__DML30_DISPLAY_MODE_VBA_H__`.

## Control Flow

This header has no executable control flow. Its role is to make the DCN30 implementation entry points visible to translation units that include it.

The implied call flow is:

1. A caller prepares a `struct display_mode_lib` with SoC, IP, and display-mode parameters.
2. The caller invokes `dml30_ModeSupportAndSystemConfigurationFull()` to evaluate supported states and select the usable DCN30 resource/clock configuration.
3. The caller invokes `dml30_recalculate()` when final derived values must be recomputed for the selected configuration.
4. Helper callers may invoke `dml30_CalculateWriteBackDISPCLK()` or `dml30_CalculateBytePerPixelAnd256BBlockSizes()` directly when they need those reusable DCN30 formulas.

## Dependencies

The header does not include the files that define `struct display_mode_lib`, `enum source_format_class`, or `enum dm_swizzle_mode`; users must include the appropriate DML/DC headers before or alongside this header. In the paired C file, those definitions are provided through `dc.h`, `../display_mode_lib.h`, and DML inline definitions.

The function signatures also depend on standard scalar types available in the kernel C environment, including `double`, `long`, and `unsigned int`.

## Integration Points

- Included by `display_mode_vba_30.c` to keep implementation signatures aligned with the exported prototypes.
- Used by other DCN30 DML/DC compilation units that need to invoke the DCN30 VBA path.
- Public helper declarations allow non-local code to reuse DCN30 writeback clock and byte/block-size calculations without reaching into static implementation helpers.
- The header forms the stable local contract around the larger hardware-derived calculation file; most DCN30 implementation details remain private static functions in the C file.

## Risks

- Because the header does not include the type definitions it references, include-order assumptions matter. A new caller that includes this header without the shared DML/DC declarations will fail to compile.
- Changing any prototype can break callers and the paired implementation. The writeback and block-size helpers use output pointers, so parameter order mistakes would compile in some cases but corrupt calculations.
- The public functions mutate `struct display_mode_lib` state through `mode_lib`; callers must provide a fully initialized object with valid array bounds and SoC/IP fields.
- The include guard name is DCN30-specific but does not include the file path. It should remain stable to avoid duplicate-declaration problems.

## Test/Build Signals

- A compile of DCN30 DML code is the main build signal: it verifies that the prototypes match `display_mode_vba_30.c` and that callers see the necessary shared type declarations.
- Warnings about conflicting types, incomplete enum declarations, or missing `struct display_mode_lib` definitions indicate include-order or signature drift.
- Link errors for `dml30_recalculate`, `dml30_ModeSupportAndSystemConfigurationFull`, `dml30_CalculateWriteBackDISPCLK`, or `dml30_CalculateBytePerPixelAnd256BBlockSizes` indicate that the paired C implementation is not compiled or the symbol names changed.
- Functional test signals are indirect: mode validation and recalculation tests that exercise DCN30 should call through these prototypes and verify support decisions, selected clocks, watermarks, and helper outputs.
