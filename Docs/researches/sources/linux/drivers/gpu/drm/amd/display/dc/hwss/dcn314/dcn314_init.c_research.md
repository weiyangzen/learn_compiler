# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_init.c

## Purpose
This file constructs DCN 3.1.4 hardware sequencer tables. It uses many DCN31/DCN30/DCN21/DCN20 routines but installs DCN314-specific ODM, DSC, pixel-rate divider, FIFO resync, DPP root-clock, DPP power-gating, plane power-gating, and link-output hooks.

## Important APIs/Data Structures
The constructor is `dcn314_hw_sequencer_construct(struct dc *dc)`. Public `dcn314_funcs` includes `dcn31_init_hw`, `dcn31_update_info_frame`, `dcn31_set_static_screen_control`, `dcn31_init_sys_ctx`, `dcn314_disable_link_output`, `dcn314_calculate_pix_rate_divider`, and other inherited hooks. Private `dcn314_private_funcs` installs `dcn314_enable_power_gating_plane`, `dcn314_dpp_root_clock_control`, `dcn314_dpp_pg_control`, `dcn314_update_odm`, `dcn314_dsc_pg_control`, `dcn314_calculate_dccg_k1_k2_values`, and `dcn314_resync_fifo_dccg_dio`.

## Control Flow
The constructor assigns the public and private static tables into `dc->hwss` and `dc->hwseq->funcs`. Later generic DC code invokes these hooks indirectly.

## Dependencies
It includes DCE110, DCN10, DCN20, DCN21, DCN30, DCN301, DCN31, and DCN314 HWSEQ headers plus `dcn314_init.h`.

## Integration Points
DCN314 ASIC setup uses this constructor to compose the generation from DCN31 base behavior and DCN314 overrides. Link disable and pixel-rate divider hooks integrate with link and DCCG sequencing beyond ordinary pipe programming.

## Risks
The generation table is a dense mix of inherited and DCN314-specific behavior. Missing a DCN314 override can leave DCN31 behavior where hardware differs. Link-output and FIFO-resync hooks affect PHY, DIO, and timing state, so regressions may appear as mode-set or blanking failures.

## Test/Build Signals
Build validates all table assignments. Runtime signals include DCN314 boot, ODM/DSC modes, DP/HMDI link disable, DCCG divider calculation, DIO FIFO resync, DPP/DSC power gating, and HPO/Z10 inherited behavior.
