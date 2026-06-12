# Research: sources/linux/drivers/net/wireless/realtek/rtw88/wow.h

## Purpose
This header defines rtw88 Wake-on-WLAN constants, wake pattern and wake reason enums, small firmware iterator data structures, linked/no-link helper predicates, and public suspend/resume prototypes.

## Important APIs/Data Structures
- `enum rtw_wow_pattern_type` classifies generated patterns as broadcast, multicast, unicast, valid, or invalid.
- `enum rtw_wake_reason` maps hardware wake reason codes for PTK/GTK rekey, deauth, disconnect, magic packet, pattern match, and NLO.
- `struct rtw_fw_media_status_iter_data` and `struct rtw_fw_key_type_iter_data` pass state through station/key iteration.
- `rtw_wow_mgd_linked()` and `rtw_wow_no_link()` inspect the selected WoW vif private state.
- `rtw_wow_suspend()` and `rtw_wow_resume()` are the exported WoW lifecycle APIs.

## Control Flow
The inline predicates cast `wow_vif->drv_priv` to `struct rtw_vif` and compare `net_type` against linked or no-link states. All broader control flow lives in `wow.c`.

## Dependencies
The header depends on `main.h`, mac80211 vif private data layout, and rtw88 net-type constants.

## Integration Points
WoW implementation uses these enums to program firmware/hardware and report wake causes to mac80211. Power-management glue calls the public suspend/resume functions when WoWLAN is requested.

## Risks
The inline predicates assume `rtwdev->wow.wow_vif` is non-NULL and points to a station vif selected by setup code; calling them before validation would dereference NULL. Wake reason constants must match firmware/hardware codes.

## Test/Build Signals
Signals include successful WoW build when PM is enabled, correct wake reason mapping, and safe linked/no-link branching during suspend/resume.
