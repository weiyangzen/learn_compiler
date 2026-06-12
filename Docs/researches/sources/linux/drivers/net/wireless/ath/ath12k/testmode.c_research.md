# Research: sources/linux/drivers/net/wireless/ath/ath12k/testmode.c

## Purpose
This file implements ath12k nl80211 testmode command handling and WMI event forwarding. It bridges user-space testmode attributes to firmware WMI commands, including segmented FTM payloads, and forwards firmware responses back through cfg80211 testmode events.

## Important APIs and Data Structures
- `ath12k_tm_cmd()` is the exported cfg80211 testmode command entry point.
- `ath12k_tm_wmi_event_unsegmented()` emits unsegmented WMI events to user space.
- `ath12k_tm_process_event()` reassembles segmented FTM events in `ab->ftm_event_obj`.
- `ath12k_tm_policy` validates `ATH_TM_ATTR_CMD`, `ATH_TM_ATTR_DATA`, `ATH_TM_ATTR_WMI_CMDID`, and version attributes.
- `ATH12K_FTM_SEGHDR_CURRENT_SEQ` and `ATH12K_FTM_SEGHDR_TOTAL_SEGMENTS` encode or decode FTM segment metadata.

## Control Flow
`ath12k_tm_cmd()` parses netlink attributes under the wiphy mutex, chooses the active radio, and dispatches by `ATH_TM_ATTR_CMD`. Version requests allocate a reply skb and publish major/minor version values. Raw WMI requests copy the caller payload into a WMI skb and patch `pdev_id` for `WMI_TAG_PDEV_SET_PARAM_CMD`. Testmode start allocates the FTM event buffer and moves hardware state from `OFF` to `TM`. FTM commands split input into `MAX_WMI_UTF_LEN` chunks, populate segment headers, send each chunk via `ath12k_wmi_cmd_send()`, and advance `ar->ftm_msgref`.

Firmware event flow goes the other direction. Unsegmented events find a radio already in testmode and publish `ATH_TM_CMD_WMI`. Segmented FTM events validate the pdev id, append segment data into `ab->ftm_event_obj.eventdata`, wait until all segments arrive, and publish `ATH_TM_CMD_WMI_FTM`.

## Dependencies
The file depends on cfg80211 testmode allocation and event APIs, netlink attribute parsing, ath12k debug helpers, WMI skb allocation and send helpers, hardware state definitions, pdev/mac id conversion, and shared testmode attribute definitions from `../testmode_i.h`.

## Integration Points
The public symbol `ath12k_tm_cmd` is called by mac80211/cfg80211 testmode plumbing. WMI event handlers elsewhere call `ath12k_tm_wmi_event_unsegmented()` or `ath12k_tm_process_event()` when firmware produces testmode responses. Hardware state `ATH12K_HW_STATE_TM`, `ATH12K_FLAG_FTM_SEGMENTED`, and `ab->ftm_event_obj` connect this file to core device lifecycle and WMI event decoding.

## Risks
Segment reassembly assumes ordered segments and uses a single shared `ftm_event_obj`, so overlapping or out-of-order FTM events can corrupt user-visible data. `ath12k_tm_get_ar()` picks the first radio in testmode, while `ath12k_tm_cmd()` has a TODO for MLO radio selection. Large or malformed segment lengths are bounded by `ATH_FTM_EVENT_MAX_BUF_LENGTH`, but sequence mismatch handling is minimal. Testmode start allocates persistent event memory and relies on later teardown paths outside this file.

## Test and Build Signals
Build coverage requires `CONFIG_NL80211_TESTMODE`. Useful runtime signals are successful `GET_VERSION`, `TESTMODE_START`, raw WMI command submission, segmented FTM command submission larger than one segment, and matching cfg80211 testmode events. Failure paths to exercise include missing attributes, non-testmode state, oversized FTM events, skb allocation failure, and invalid pdev id in firmware events.
