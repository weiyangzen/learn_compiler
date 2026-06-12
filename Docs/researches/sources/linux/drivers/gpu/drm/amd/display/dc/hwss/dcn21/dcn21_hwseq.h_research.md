# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_hwseq.h

## Purpose
This header declares DCN 2.1-specific HWSS helpers for system-context setup, power optimization, ABM/backlight control, and workarounds.

## Important APIs/Data Structures
It declares `dcn21_init_sys_ctx`, `dcn21_s0i3_golden_init_wa`, optimized power state hooks, `dcn21_PLAT_58856_wa`, DMUB ABM pipe setup, ABM disable/pipe/backlight functions, and `dcn21_is_abm_supported`. It includes `hw_sequencer_private.h` and forward declares `struct dc`.

## Control Flow
No code executes from the header. It defines the callable surface consumed by DCN21 and later init tables.

## Dependencies
The declarations depend on core DC types such as `dce_hwseq`, `dc_phy_addr_space_config`, `dc_state`, `pipe_ctx`, `abm`, `set_backlight_level_params`, and `dc_stream_state`.

## Integration Points
This header is included by DCN21 init and later DCN3-family init files that reuse the DCN21 ABM and power-management helpers.

## Risks
Because the functions are assigned to generic function tables, prototype accuracy is important. Missing declarations would either break the build or force call sites to include implementation-specific files.

## Test/Build Signals
Compiler type checking is the primary signal. Runtime confidence comes from ABM/backlight and optimized power-state hooks executing successfully through HWSS tables.
