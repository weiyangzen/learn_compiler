# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_init.c

## Purpose
This file constructs DCN 3.1 hardware sequencer tables by combining DCN30/DCN21/DCN20 behavior with DCN31-specific init, infoframe, Z10, static-screen, system-context, reset, HPO, and power-gating hooks.

## Important APIs/Data Structures
The constructor is `dcn31_hw_sequencer_construct(struct dc *dc)`. `dcn31_funcs` installs `dcn31_init_hw`, `dcn31_update_info_frame`, `dcn31_set_static_screen_control`, `dcn31_init_sys_ctx`, `dcn31_z10_restore`, `dcn31_z10_save_init`, and `dcn31_setup_hpo_hw_control`. `dcn31_private_funcs` installs `dcn31_reset_hw_ctx_wrap`, `dcn31_enable_power_gating_plane`, `dcn31_hubp_pg_control`, `dcn31_dsc_pg_control`, and HPO setup.

## Control Flow
The constructor assigns static public and private function tables into `dc->hwss` and `dc->hwseq->funcs`. Runtime calls are indirect through those tables.

## Dependencies
It includes DCE110, DCN10, DCN20, DCN21, DCN30, DCN301, and DCN31 HWSEQ headers plus `dcn31_init.h`.

## Integration Points
DCN31 resource setup uses this constructor. DCN314 uses a similar table shape and reuses many of the DCN31 functions.

## Risks
The table intentionally leaves some DCN30 features out, such as `wait_for_all_pending_updates`, while keeping underflow debug data. The inheritance mix must reflect DCN31 hardware, especially HPO, power gating, and system-context differences.

## Test/Build Signals
Build validates table entries. Runtime signals include DCN31 boot, HPO control, Z10 save/restore, DSC/HUBP power gating, infoframe update, static-screen control, and reset behavior.
