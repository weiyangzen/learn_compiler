# Research: sources/linux/drivers/net/wireless/realtek/rtw89/wow.c

## Purpose
This file implements rtw89 WoWLAN support. It prepares wake triggers, preserves and restores key/PN state, translates cfg80211 packet patterns into hardware CAM entries, handles PNO/net-detect offload, switches between normal and WoW firmware, configures MAC/HCI state for low power, and reports wake reasons to mac80211.

## Important APIs/Data Structures
Public APIs are `__rtw89_wow_parse_akm()`, `rtw89_wow_suspend()`, and `rtw89_wow_resume()` under `CONFIG_PM`. Internally it uses `struct rtw89_wow_param`, key-info/GTK/AOAC report structures, `struct rtw89_wow_cam_info`, `struct rtw89_cipher_info`, `struct rtw89_set_key_info_iter_data`, and PNO packet offload list entries. Cipher support is described by `rtw89_cipher_info_defs[]`.

## Control Flow
Association requests can update the stored AKM. Suspend clears previous state, records requested wakeups, selects one station/no-link vif, parses patterns, constructs key info, enters PS/deep PS, writes pattern CAM, configures wake or PNO firmware state, swaps to WoW firmware, disables normal TRX, and checks firmware WoW status. Resume reverses the sequence: pre-enables TRX, collects AOAC reports before and after RX is restored, updates key PN/rekey state, swaps back to normal firmware, disables wake configuration, clears pattern CAM/PNO offloads, leaves power save, reports wake reason, and clears wake flags.

## Dependencies
The file depends on mac80211 key iteration/rekey APIs, cfg80211 WoWLAN structures, firmware H2C/C2H commands, CAM role/key updates, MAC generation ops, HCI control hooks, PS helpers, PHY restore operations, scan offload, and utility PN/address helpers.

## Integration Points
mac80211 suspend/resume paths call the public WoW functions. TX association handling calls `rtw89_wow_parse_akm()` via the inline wrapper in `wow.h`. Firmware integration includes AOAC report reads, pattern CAM updates, PNO scan offload, wakeup control/global toggles, role restore, general packet restore, and firmware download.

## Risks
WoW state spans firmware, MAC, HCI, keys, scan offload, and mac80211. Ordering matters: AOAC RX IVs are read before interrupts/RX are enabled, then TX IV and rekey info can be read after. Pattern mask translation shifts Ethernet-frame masks to hardware 802.11/LLC alignment and rejects invalid destination-address types. Firmware swap failures must not leave interrupts disabled. Only one suitable station vif/link is selected.

## Test/Build Signals
Build signals require `CONFIG_PM` consumers, firmware command prototypes, CAM/MAC/HCI ops, and key helpers. Runtime signals include suspend success, firmware WoW status polling, wake reason reports, GTK rekey notification, pattern CAM H2C success, PNO probe offload list cleanup, and restored connectivity after resume.
