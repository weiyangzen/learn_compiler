# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_hwseq.h

## Purpose
This header declares the DCN 3.1 HWSS functions implemented in `dcn31_hwseq.c`.

## Important APIs/Data Structures
The API surface covers hardware init, DSC and plane power gating, infoframes, Z10 save/restore, HUBP power gating, system-context init, hardware-context reset, backlight, ABM support, pipe init, HPO hardware control, and static-screen control. It includes `hw_sequencer_private.h` and forward declares `struct dc`.

## Control Flow
No executable code is present. Declarations are consumed by DCN31 and later generation init tables.

## Dependencies
The header depends on shared HWSS/private types such as `dce_hwseq`, `pipe_ctx`, `dc_state`, `dc_phy_addr_space_config`, `set_backlight_level_params`, `dc_stream_state`, and `dc_static_screen_params`.

## Integration Points
`dcn31_init.c` installs these routines. `dcn314_init.c` also uses several declarations from this header to compose DCN314 behavior.

## Risks
Prototype mismatch can break function-table assignment. Declared but unused or externally implemented entries must stay consistent with the selected generation tables.

## Test/Build Signals
Compiler type checking is the main signal. Runtime validation occurs through DCN31/DCN314 HWSS hooks that use these declarations.
