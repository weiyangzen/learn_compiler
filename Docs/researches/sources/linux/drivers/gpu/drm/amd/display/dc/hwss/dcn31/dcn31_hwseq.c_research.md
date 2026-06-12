# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_hwseq.c

## Purpose
This file implements DCN 3.1-specific hardware sequencing for initialization, memory low-power setup, DSC/HUBP power gating, infoframes including HPO DP, Z10 save/restore, system aperture setup, backend reset, HPO hardware control, static-screen triggers, and DMUB ABM backlight control.

## Important APIs/Data Structures
Key exports include `dcn31_init_hw`, `dcn31_dsc_pg_control`, `dcn31_enable_power_gating_plane`, `dcn31_update_info_frame`, `dcn31_z10_save_init`, `dcn31_z10_restore`, `dcn31_hubp_pg_control`, `dcn31_init_sys_ctx`, `dcn31_reset_hw_ctx_wrap`, `dcn31_setup_hpo_hw_control`, `dcn31_set_static_screen_control`, and `dcn31_set_backlight_level`. Important structures include `dc`, `dce_hwseq`, `resource_pool`, `pipe_ctx`, `dc_state`, `dc_link`, `timing_generator`, `abm`, `panel_cntl`, `union dmub_rb_cmd`, and hubbub aperture config.

## Control Flow
Initialization sets clocks and BIOS state, initializes DCCG, applies memory low-power policy, derives reference clocks, initializes physical link encoders, blanks DP displays, enables plane power gating, initializes pipes when appropriate, initializes audio/panel/ABM, powers DIO memory, disables HPO hardware control, enables clock gating, initializes watermarks and pstate controls, and queries DMUB capabilities. Power-gating routines set IP request enable, update domain registers, wait for PGFSM state, and coordinate root-clock optimization. Backend reset walks old pipes in reverse, disables stream/backend resources, handles eDP blanking, DSC disable, DPMS off, audio release, and transient link encoder assignment.

## Dependencies
The file depends on DCE HWSEQ, DCN10/DCN21 helpers, DCCG, clock manager, hubp/hubbub, timing generator, OPP, IPP, MPC, MCIF writeback, DMUB service/outbox, link service, link encoder config, VPG, I2C, ABM LCD, and DIO interfaces. Register helper macros drive domain power and HPO registers.

## Integration Points
`dcn31_init.c` installs these functions into the DCN31 public/private HWSS tables. DCN314 reuses several DCN31 functions, including init, reset, static-screen, Z10, HPO, and system-context behavior.

## Risks
Boot sequencing is sensitive to accelerated mode, seamless boot, eDP ODM, endpoint type, and firmware capability state. Power-gating instance mappings and root-clock toggles must match hardware. Backend reset affects DPMS, DSC, audio, and link encoder ownership. ABM backlight control skips DMUB backlight command for AMD AUX control type.

## Test/Build Signals
Build should catch prototype mismatches and missing conditional symbols. Runtime signals include DCN31 boot, eDP/DP link handling, HPO DP infoframes, Z10 save/restore, DSC/HUBP power gating, static-screen triggers, backend reset during modesets, ABM/backlight, and suspend/resume.
