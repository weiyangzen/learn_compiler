# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_panel_replay.c

## Purpose
`link_dp_panel_replay.c` implements VESA Panel Replay setup and DMUB command plumbing, with dispatch support for Freesync Replay through the eDP panel-control path. It configures sink DPCD replay registers, ALPM, frame skipping, static-screen parameters for external DP, and DMUB state/control commands.

## Important APIs/Data Structures
Public APIs are `dp_setup_replay`, `dp_pr_get_panel_inst`, `dp_pr_enable`, `dp_pr_copy_settings`, `dp_pr_update_state`, `dp_pr_set_general_cmd`, and `dp_pr_get_state`. Private helpers include `dp_pr_calc_num_static_frames`, `dp_pr_set_static_screen_param`, and `dp_setup_panel_replay`. Key data structures include `struct replay_context`, `union dmub_rb_cmd`, `struct dmub_cmd_pr_*` payloads, replay DPCD unions, `dc_static_screen_params`, `dc_stream_state`, and the current `pipe_ctx`.

## Control Flow
Setup clears replay config DPCD registers, verifies support and replay block availability, finds the panel instance, builds hardware-instance context from AUX/link encoder/pipe timing, copies settings to DMUB, and then writes replay enable/config, ALPM, and frame-skipping DPCD state. `dp_setup_replay` dispatches between VESA Panel Replay and Freesync Replay. `dp_pr_enable` avoids duplicate state changes, sets static-screen triggers for non-embedded DP when enabling, sends a DMUB PR enable command, and updates `replay_allow_active`. State and general command helpers wrap DMUB PR commands. `dp_pr_get_state` polls a GPINT reply until a non-invalid state or retry limit.

## Dependencies
The file includes `link_dp_panel_replay.h`, `link_edp_panel_control.h`, `link_dpcd.h`, `dm_helpers.h`, `dc/dc_dmub_srv.h`, and `dce/dmub_replay.h`. It uses DPCD read/write helpers, DMUB command execution, current DC state pipe resources, timing math, and eDP replay helpers.

## Integration Points
Panel Replay integrates with link capability data populated by DP capability detection, with HPD IRQ handling for replay error recovery, with DMUB replay firmware, and with stream/pipe state for instance mapping and DSC/FEC flags. External DP replay also interacts with static-screen detection.

## Risks
Several paths assume an active current-state pipe matching the link and a valid link encoder/DDC pin. `dp_pr_get_state` can loop up to 1001 attempts before asserting on invalid state. DPCD writes are not all checked for failure. Only DP SST is supported by panel instance discovery and copy settings, with comments noting MST is not handled.

## Test/Build Signals
Build signals include DMUB PR command layouts and replay DPCD definitions. Runtime signals include successful replay setup on supported links, DMUB command completion, correct panel instance mapping, replay enable toggling, ALPM/frame-skip DPCD writes, and non-invalid replay state returned by GPINT.
