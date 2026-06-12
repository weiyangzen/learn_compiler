# Research: sources/linux/drivers/net/wireless/ath/ath10k/testmode.c

## Purpose
Implements cfg80211 testmode support for ath10k factory/UTF firmware. It lets userspace query interface version, start/stop UTF firmware, send raw WMI or segmented TLV/FTM commands, and receive UTF events.

## Important APIs/Data Structures
Public functions are `ath10k_tm_cmd()`, `ath10k_tm_event_wmi()`, and `ath10k_testmode_destroy()`. It uses netlink attributes from `testmode_i.h`, `ath10k_tm_policy`, UTF firmware components in `ar->testmode.utf_mode_fw`, event reassembly buffer `ar->testmode.eventdata`, and `wmi_ftm_cmd` segment headers.

## Control Flow
`ath10k_tm_cmd()` parses netlink attributes and dispatches commands. UTF start requires `ATH10K_STATE_OFF`, fetches API 2 or legacy API 1 UTF firmware, borrows board/OTP data from normal firmware when needed, initializes code swap, powers up HIF in UTF mode, allocates event buffer, and starts core. WMI/TLV commands require `ATH10K_STATE_UTF`; TLV commands segment payloads into `MAX_WMI_UTF_LEN` chunks. WMI events are consumed only while `utf_monitor` is true and are sent to userspace either directly or after segmented reassembly.

## Dependencies
Depends on cfg80211 testmode APIs, netlink attributes, firmware loader, ath10k core/HIF/WMI/WMI-TLV/HW/debug, and code-swap support.

## Integration Points
mac80211 invokes `ath10k_tm_cmd` through testmode. WMI event reception calls `ath10k_tm_event_wmi` so UTF firmware events bypass normal mac80211 paths. Firmware lifecycle shares core start/stop and HIF power routines with normal mode.

## Risks
State transitions are sensitive: UTF must not start while normal interfaces are active. Event segmentation assumes ordered sequences and a fixed max buffer. The legacy API 1 firmware path forces WMI/HTT versions, which can be wrong for unexpected firmware. Error cleanup must release firmware, codeswap, HIF power, and event data in the right order.

## Test/Build Signals
Build requires `CONFIG_NL80211_TESTMODE`; otherwise `testmode.h` stubs are used. Runtime signals include successful GET_VERSION replies, UTF firmware start/stop logs, WMI command round trips, segmented FTM event delivery, and no lingering UTF state after destroy/remove.
