# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_phy.c

## Purpose
`link_dp_phy.c` implements basic DP PHY operations and keeps software link state synchronized with hardware output state. It powers the receiver through DPCD, enables and disables DP link output, programs lane drive settings, and manages FEC ready/enable state.

## Important APIs/Data Structures
Public APIs are `dpcd_write_rx_power_ctrl`, `dp_enable_link_phy`, `dp_disable_link_phy`, `dp_set_hw_lane_settings`, `dp_set_drive_settings`, `dp_set_fec_ready`, and `dp_set_fec_enable`. Important structures are `struct dc_link`, `struct link_resource`, `struct dc_link_settings`, `struct link_training_settings`, `struct link_hwss`, and `struct link_encoder`. The file also uses `link->cur_link_settings`, `link->cur_lane_setting`, and `link->fec_state`.

## Control Flow
Receiver power writes set `DP_SET_POWER` to D0 or D3 unless synchronous link training is in progress. Enabling PHY copies requested settings into `cur_link_settings`, invokes hardware sequencing through `dc->hwss.enable_dp_link_output`, then powers the receiver. Disabling optionally powers the receiver down, disables hardware output, clears current link settings, and notifies the clock manager. Lane programming selects link HWSS, skips non-immediate LTTPR offsets except for fixed-VS/128b-132b cases, calls the hardware lane-setting hook, and copies current lane settings. FEC ready writes DPCD FEC configuration and calls encoder hooks; FEC enable waits 7 microseconds after training before enabling when ready.

## Dependencies
The file includes `link_dp_phy.h`, `link_dpcd.h`, `link_dp_training.h`, `link_dp_capability.h`, `clk_mgr.h`, `resource.h`, `link_enc_cfg.h`, and `atomfirmware.h`. It depends on hardware sequencing callbacks, link encoder callbacks, DPCD writes, training lane conversion helpers, and capability policy (`dp_should_enable_fec`, `dp_parse_lttpr_repeater_count`, `link_dp_get_encoding_format`).

## Integration Points
Training code calls PHY helpers to enable output, set test patterns/lane settings, set FEC readiness, and disable output after failed attempts. Capability verification uses PHY enable/disable around test training. DPMS and commit flows rely on current link state being updated here.

## Risks
FEC logic requires a valid link encoder and can differ depending on unified link encoder assignment. The LTTPR skip logic is subtle: wrong offset decisions can program hardware at the wrong hop or fail to program a fixed-VS path. Receiver power-down is skipped for several workarounds; changes can affect sink wake behavior. `dp_set_fec_enable` silently returns if encoder callbacks are missing.

## Test/Build Signals
Build signals include matching hardware sequencing and encoder callback definitions. Runtime signals include receiver DPCD power transitions, correct `cur_link_settings`/lane state updates, successful PHY output enable/disable, clock-manager rate notifications, and FEC ready/enabled state transitions on supported links.
