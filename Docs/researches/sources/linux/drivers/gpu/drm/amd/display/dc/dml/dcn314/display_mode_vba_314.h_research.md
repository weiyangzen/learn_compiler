# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.h

## Purpose
This header declares the DCN 3.1.4 VBA-facing entry points used by the display mode library. It exposes the generation-specific recalculation, full mode-support search, and writeback DISPCLK helper without exposing the implementation formulas from the corresponding VBA source.

## Important APIs/Data Structures
- Include guard: `__DML314_DISPLAY_MODE_VBA_H__`.
- `dml314_recalculate(struct display_mode_lib *mode_lib)` refreshes derived VBA values for an already selected mode state.
- `dml314_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)` runs the full DCN 3.1.4 mode-support and system-configuration calculation.
- `dml314_CalculateWriteBackDISPCLK(...)` computes the writeback display clock requirement from writeback format, pixel clock, scaling ratios, taps, source/destination widths, timing total, and writeback line buffer size.
- The header references `struct display_mode_lib` and `enum source_format_class` supplied by the surrounding DML include stack.

## Control Flow
The file has no runtime control flow. It is a compile-time interface: callers include it after the relevant DML type declarations, pass an initialized `display_mode_lib`, and then read mutated state from that object after the called routine completes. The writeback helper is a pure calculation-style API returning a `double` clock value.

## Dependencies
- Depends on prior visibility of `struct display_mode_lib` and `enum source_format_class`; this header does not include the defining DML headers itself.
- The declared functions are implemented outside this header, in the DCN 3.1.4 VBA implementation.
- Semantically depends on the `mode_lib->vba`, `mode_lib->ip`, and `mode_lib->soc` layouts that the implementation reads and writes.

## Integration Points
- Selected by DCN 3.1.4 DML initialization and validation paths to invoke generation-specific mode-support logic.
- The two `mode_lib` entry points integrate with callers that prepare mode inputs in-place and expect selected clocks, topology, watermarks, prefetch, and support flags to be written back into `mode_lib`.
- `dml314_CalculateWriteBackDISPCLK()` integrates writeback timing constraints into mode validation and clock budgeting for writeback-enabled configurations.

## Risks
- Include order matters because this header relies on externally declared DML types.
- The mode-support functions return `void`; callers must inspect DML state for success, selected voltage, and failure status rather than checking a direct return code.
- Signature drift would break generation dispatch tables and callers that bind to DCN 3.1.4-specific VBA functions.
- The writeback helper takes many scalar parameters with related units; mismatched units or stale scaling/tap values can silently produce an incorrect clock requirement.

## Test/Build Signals
- Build signal: callers must compile with visible declarations for `struct display_mode_lib` and `enum source_format_class`, and the linker must resolve all three `dml314_*` functions.
- Behavioral signal: DCN 3.1.4 mode validation should update the expected selected clocks, pipe split/ODM choices, prefetch support, writeback clock needs, and watermark-related VBA outputs.
- Header-only changes have no standalone runtime coverage; validation comes from building the AMD display DML code and running mode-validation cases that exercise recalculation, full support search, and writeback-enabled modes.
