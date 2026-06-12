# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_init.c

## Purpose
This file constructs the DCN 2.1 hardware sequencer dispatch tables, combining DCN10/DCN20 behavior with DCN21 power, ABM, and system-context hooks.

## Important APIs/Data Structures
The public constructor is `dcn21_hw_sequencer_construct(struct dc *dc)`. `dcn21_funcs` installs `dcn21_init_sys_ctx`, `dcn21_optimize_pwr_state`, `dcn21_exit_optimized_pwr_state`, `dcn21_set_backlight_level`, `dcn21_set_abm_immediate_disable`, `dcn21_set_pipe`, and `dcn21_is_abm_supported`. `dcn21_private_funcs` adds `dcn21_s0i3_golden_init_wa` and `dcn21_PLAT_58856_wa` along with DCN20 private hooks.

## Control Flow
The constructor assigns `dc->hwss` and `dc->hwseq->funcs` from static tables. All runtime behavior occurs through later indirect calls made by the display core.

## Dependencies
The file includes DCE110, DCN10, DCN20, and DCN21 HWSEQ headers plus `dcn21_init.h`. This makes DCN21 a function-table specialization over previous generations.

## Integration Points
Resource construction for DCN21 calls this constructor. Later DCN3 variants reuse many DCN21 table entries for ABM/backlight and optimized clock state transitions.

## Risks
Incorrect table inheritance can route DCN21 hardware into incompatible lower-generation behavior. Optional feature hooks such as ABM support and workarounds must match the ASIC capability set.

## Test/Build Signals
Build catches function-pointer signature mismatches. Runtime signals include boot/init, ABM support, backlight, optimized power state, visual confirm, DCC/DSC power gating, and DCN21-specific workaround paths.
