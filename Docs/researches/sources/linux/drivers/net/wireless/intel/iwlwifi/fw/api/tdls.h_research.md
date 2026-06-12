# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/tdls.h

## Purpose

`tdls.h` defines the firmware ABI for Tunneled Direct Link Setup support, especially TDLS channel switching, TDLS peer configuration, PTI template transmission, and TDLS sequence reporting. It lets firmware help manage peer-to-peer direct-link operation while the station remains associated through an AP.

## Important APIs and Data Structures

- `IWL_TDLS_STA_COUNT` limits the number of TDLS peers represented in the command.
- `iwl_tdls_channel_switch_type` distinguishes channel-switch request and response operations.
- `iwl_tdls_channel_switch_timing` carries GP2 frame timestamp, maximum off-channel duration, peer switch time, and switch timeout.
- `iwl_tdls_channel_switch_frame` embeds a TX command template, data offset, switch timing IE offset, and bounded frame bytes.
- `iwl_tdls_channel_switch_cmd_tail` and `iwl_tdls_channel_switch_cmd` combine switch type, peer station ID, destination channel info, timing, and frame template.
- `iwl_tdls_channel_switch_notif` reports channel-switch status, off-channel duration, and current peer station ID.
- `iwl_tdls_sta_info`, `iwl_tdls_config_cmd`, `iwl_tdls_config_sta_info_res`, and `iwl_tdls_config_res` configure per-peer FW-based TX TIDs/SSNs, initiator status, PTI request template, and return last sequence numbers.

## Control Flow

TDLS setup configures peer information with `iwl_tdls_config_cmd`, including the MAC context, AP-facing TX sequence state, per-peer FW TX sequence state, and PTI request template. Channel switching sends `iwl_tdls_channel_switch_cmd` with the peer, target channel, timing data, and request/response frame template. Firmware then performs or attempts the off-channel operation and reports status with `iwl_tdls_channel_switch_notif`. Configuration responses return the last sequence numbers used by firmware so host state can remain synchronized.

## Dependencies

The header includes `fw/api/tx.h` for embedded `iwl_tx_cmd` templates and `fw/api/phy-ctxt.h` for `iwl_fw_channel_info`. It also depends on station IDs and MAC id/color values from the wider iwlwifi firmware API and standard endian types.

## Integration Points

TDLS integrates with station table management, channel context/PHY configuration, firmware TX templating, AP power-save/PTI behavior, off-channel scheduling, and mac80211 TDLS state. The peer `sta_id` fields connect directly to `sta.h`, while channel info connects to PHY context configuration.

## Risks

The main risks are timing and sequence synchronization. Incorrect GP2 timestamps, switch timing offsets, template offsets, or SSN values can cause failed channel switches or sequence-number divergence. Embedded TX command templates must match `tx.h` layout and firmware version. The fixed TDLS peer count also requires careful bounds handling.

## Test and Build Signals

Build signals include successful inclusion of `tx.h` and `phy-ctxt.h` and structure-size compatibility for embedded TX commands. Runtime validation should cover TDLS peer configuration, channel-switch request and response flows, PTI template use, notification status handling, sequence-number reconciliation, and peer-count boundary handling.
