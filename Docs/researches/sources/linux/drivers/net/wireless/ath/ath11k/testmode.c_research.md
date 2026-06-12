# Research: sources/linux/drivers/net/wireless/ath/ath11k/testmode.c

## Purpose

`testmode.c` implements nl80211 vendor testmode plumbing for ath11k. It accepts userspace test commands, forwards raw or FTM WMI payloads to firmware, and relays WMI test events back to userspace, including segmented FTM event aggregation.

## Important APIs/Data Structures

- `ath11k_tm_policy` validates testmode netlink attributes for command, data, WMI command ID, and version fields.
- `ath11k_tm_wmi_event()` is the event entry point and dispatches to segmented or unsegmented handling based on `ATH11K_FLAG_FTM_SEGMENTED`.
- `ath11k_tm_cmd()` is the command entry point and supports `ATH_TM_CMD_GET_VERSION`, `ATH_TM_CMD_WMI`, `ATH_TM_CMD_TESTMODE_START`, and `ATH_TM_CMD_WMI_FTM`.
- FTM segmentation uses `ATH11K_FTM_SEGHDR_CURRENT_SEQ`, `ATH11K_FTM_SEGHDR_TOTAL_SEGMENTS`, `struct wmi_ftm_cmd`, `struct wmi_ftm_event_msg`, `ab->testmode.eventdata`, `expected_seq`, and `data_pos`.
- Netlink integration uses `cfg80211_testmode_alloc_reply_skb()`, `cfg80211_testmode_reply()`, `cfg80211_testmode_alloc_event_skb()`, and `cfg80211_testmode_event()`.

## Control Flow

For firmware events, `ath11k_tm_wmi_event()` chooses unsegmented or segmented handling. Unsegmented events find a radio in FTM state, allocate an event skb, attach command ID and raw data, and emit it. Segmented events parse WMI TLVs, validate the pdev ID, append segment data into `ab->testmode.eventdata`, and emit a combined netlink event when all segments have arrived.

For userspace commands, `ath11k_tm_cmd()` parses netlink attributes and dispatches by command ID. Version requests return major/minor attributes. `TESTMODE_START` requires the radio to be off, allocates the FTM aggregation buffer, switches state to FTM, and resets the message reference. Raw WMI commands validate payload and command ID, patch pdev or vdev IDs inside the TLV payload when required, allocate a WMI skb, and send it. FTM WMI commands require FTM state, set the segmented flag, split the user payload into `MAX_WMI_UTF_LEN` chunks, wraps each chunk in FTM segment headers, sends all chunks as `WMI_PDEV_UTF_CMDID`, then increments `ftm_msgref`.

## Dependencies

The file depends on `testmode.h`, `debug.h`, `wmi.h`, `hw.h`, `core.h`, `../testmode_i.h`, Linux netlink APIs, cfg80211 testmode APIs, ath11k WMI allocation/send helpers, state constants, pdev/vdev ID mapping, and `ar->conf_mutex` plus `ar->data_lock`.

## Integration Points

The userspace-facing integration point is nl80211 testmode. Firmware-facing integration is WMI command/event transport. The file also integrates with ath11k radio state management by requiring `ATH11K_STATE_OFF` before entering FTM and requiring `ATH11K_STATE_FTM` for segmented FTM commands/events.

## Risks

Segment aggregation trusts ordering via counters but does not explicitly compare `current_seq` against `expected_seq`, so out-of-order or duplicate segments could corrupt aggregated data until length checks fail or userspace detects bad payload. `TESTMODE_START` allocates `eventdata`; lifetime cleanup is not visible in this file and must be handled elsewhere. Raw WMI commands patch IDs inside caller-provided TLVs, so malformed or unexpected tags can lead to firmware-side rejection despite host length checks.

## Test/Build Signals

Build signals include compiling with `CONFIG_NL80211_TESTMODE` and resolving cfg80211 testmode, netlink, and WMI helpers. Runtime signals include successful version replies, rejection of missing attributes, ability to enter FTM only from off state, successful raw WMI and segmented FTM command sends, and userspace receipt of both unsegmented and reassembled segmented events. Negative tests should cover oversized event aggregation and invalid pdev/vdev contexts.
