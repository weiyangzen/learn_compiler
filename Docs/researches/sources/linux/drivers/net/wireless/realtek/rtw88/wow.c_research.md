# Research: sources/linux/drivers/net/wireless/realtek/rtw88/wow.c

## Purpose
This file implements rtw88 Wake-on-WLAN support: wake reason reporting, pattern CAM programming, pattern CRC/mask translation, firmware AOAC/security setup, reserved-page switching, firmware swapping between normal and WoW images, PNO setup, power-save transitions, TRX stop/resume, and public suspend/resume entry points.

## Important APIs/Data Structures
- Public APIs are `rtw_wow_suspend()` and `rtw_wow_resume()`.
- `rtw_wow_show_wakeup_reason()` maps hardware wake reason codes to `cfg80211_wowlan_wakeup`.
- Pattern helpers generate `struct rtw_wow_pattern`, write/clear wake pattern CAM, and compute Realtek CRC16.
- Firmware helpers configure security type, disconnect decision, keepalive, NLO/PNO, channel switch, WoWLAN control, and remote wake.
- `struct rtw_wow_param` stores selected vif, flags, patterns, PNO request, saved TX pause, and IPS state.

## Control Flow
Suspend first records requested wakeups and selects one station vif, optionally copies PNO data, leaves normal power save, stops TRX, downloads WoW firmware, sets `RTW_FLAG_WOWLAN`, downloads WoW reserved pages, starts firmware WoW features, stops HCI, restarts BB, prevents MAC reset on supported HCIs, and enters WoW power-save state. Resume checks WoW flag, leaves WoW power save, reports wake reason, redoes HCI setup/start, disables firmware WoW features, swaps back normal firmware, restores normal reserved pages, resumes RX DMA/BB/watchdog, restores IPS if needed, and clears wakeup state.

## Dependencies
The file depends on rtw88 firmware command APIs, register definitions, debug/mac/ps helpers, `check_hw_ready()`, mac80211/cfg80211 WoWLAN and scheduled-scan structures, key iteration, reserved-page management, HCI setup/start/stop, and power-save helpers.

## Integration Points
mac80211 suspend/resume paths call the public APIs. Firmware image management integrates with `rtw_download_firmware()` and reserved pages. Pattern matching programs hardware CAM registers. TX/RX and HCI transports are stopped/restarted around the firmware state change. Security CAM/key state informs AOAC firmware security type.

## Risks
WoW sequencing is fragile: firmware swap, reserved-page download, HCI stop/start, and BB/RX DMA state must be ordered correctly. Pattern translation assumes OS Ethernet-frame masks and hardware LLC/802.11 framing differences. Only one station vif is supported. PNO allocation failures silently disable net-detect. Unsupported HCI types cannot apply the MAC-reset avoidance workaround.

## Test/Build Signals
Signals include successful suspend with magic packet, disconnect, GTK rekey failure, pattern, and PNO wake sources; correct wake reason reporting; firmware WoW enable/disable status polling; association preserved after resume; and no leaked PNO allocations or stale WoW flags after failures.
