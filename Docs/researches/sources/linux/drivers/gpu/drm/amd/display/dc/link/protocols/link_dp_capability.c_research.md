# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_capability.c

## Purpose
`link_dp_capability.c` retrieves, parses, bounds, verifies, and decides DisplayPort link capabilities. It centralizes DPCD capability reads, LTTPR discovery, active dongle/branch parsing, FEC/DSC and 128b/132b capability handling, cable ID policy, link setting selection, fallback policy, and verified link capability training.

## Important APIs/Data Structures
Public APIs include `detect_dp_sink_caps`, `detect_edp_sink_caps`, `dp_get_max_link_cap`, `dp_get_max_link_enc_cap`, `dp_get_verified_link_cap`, `link_dp_get_encoding_format`, `mst_decide_link_encoding_format`, `dp_retrieve_lttpr_cap`, `dp_parse_lttpr_repeater_count`, `dp_get_closest_lttpr_offset`, `dp_is_sink_present`, `dp_is_lttpr_present`, `dp_is_fec_supported`, `dp_should_enable_fec`, `is_dp_active_dongle`, `is_dp_branch_device`, `dpcd_write_cable_id_to_dprx`, `link_decide_link_settings`, `edp_decide_link_settings`, `decide_edp_link_settings_with_dsc`, `decide_fallback_link_setting`, `dp_verify_link_cap_with_retries`, `dp_overwrite_extended_receiver_cap`, `dp_get_lttpr_count`, and `edp_get_alpm_support`. Key data includes `struct dc_link_settings`, `struct dpcd_caps`, `struct dp_lt_fallback_entry`, `fail_safe_link_settings`, cable ID unions, dongle caps, LTTPR caps, DSC/FEC caps, and eDP rate tables.

## Control Flow
Capability retrieval configures AUX timeout, reads LTTPR caps, wakes AUX if needed, sets LTTPR transparent mode and total count, writes source-specific DPCD data, reads base or extended receiver caps, parses branch/MST/dongle state, applies known dongle and panel quirks, reads FEC/DSC/128b-132b/replay/tunneling/cable data, and records detected caps on `dc_link`. eDP detection extends this with supported eDP link rates, backlight, PSR, ALPM, PR, OLED emission, DRR, MSO, and general eDP caps. Link-setting decision chooses preferred, MST, virtual, eDP optimized, DSC-aware eDP, or generic DP minimum-bandwidth settings. Link verification trains from a known maximum, falls back until success or fail-safe, and retries while tracking link-loss indications.

## Dependencies
The file includes `link_dp_capability.h`, `link_ddc.h`, `link_dpcd.h`, `link_dp_dpia.h`, `link_dp_phy.h`, `link_edp_panel_control.h`, `link_dp_irq_handler.h`, DP trace, link detection, link validation, training, firmware, resource, link encoder config, DMUB service, and GPIO service headers. It depends heavily on DPCD core reads/writes, training, PHY, encoder caps, DMUB cable ID commands, GPIO DDC access, and current DC resource state.

## Integration Points
This file feeds nearly every later DP protocol step: training uses its encoding, fallback, FEC, and LTTPR policies; PHY uses FEC policy; DPIA code stores tunneling data here; IRQ handling uses branch/link-loss helpers; validation uses link-setting decisions and verified caps; replay setup uses replay capability fields. `verified_link_cap` and `reported_link_cap` are central handoff fields on `dc_link`.

## Risks
The capability path includes many hardware workarounds and quirk checks keyed on DPCD revision, branch IDs, firmware revisions, USB4/TBT3 mode, and debug flags. AUX timeout and LTTPR mode sequencing can affect whether downstream DPCD reads work. Cable ID policy intentionally avoids limiting when cable data is zero, so pre-training remains important. Fallback policy differs between 8b/10b and 128b/132b, and incorrect ordering can choose unsupported bandwidth. Several DPCD reads log errors but continue with default or partial caps.

## Test/Build Signals
Build signals include availability of numerous DPCD unions and display-core helpers. Runtime signals include successful sink cap detection, correct reported and verified link caps, MST and dongle detection, DSC/FEC capability logging, UHBR rate discovery, cable ID writeback, eDP supported-rate parsing, link verification fallback to safe settings when training fails, and GPIO sink-present checks for native/passive DP.
