# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_wlan_util.c

## Purpose

`rtw_wlan_util.c` contains WLAN utility logic for rtl8723bs: rate table conversion, basic-rate setup, dynamic-management flags, operating channel/bandwidth state, CAM key table management, WMM/EDCA negotiation, HT/ERP association handling, beacon consistency checks, vendor/IOT detection, station rate capability updates, ADDBA processing, TSF helpers, and MAC ID allocation.

This file bridges MLME state, station state, security CAM programming, and HAL register configuration. It is less a single subsystem than a shared policy/helper layer used during association, beacon processing, transmit setup, and key installation.

## Important APIs/Data Structures

- Rate helpers: `networktype_to_raid_ex()`, `ratetbl_val_2wifirate()`, `ratetbl2rateset()`, `get_rate_set()`, `set_mcs_rate_by_mask()`, `update_basic_rate_table()`, and `update_basic_rate_table_soft_ap()`.
- Dynamic management and channel helpers: `Save_DM_Func_Flag()`, `Restore_DM_Func_Flag()`, `Switch_DM_Func()`, `set_msr()`, `rtw_get_oper_ch()`, `rtw_set_oper_ch()`, `rtw_set_oper_bw()`, `rtw_set_oper_choffset()`, `rtw_get_center_ch()`, `r8723bs_select_channel()`, and `set_channel_bwmode()`.
- Association state helpers: `get_my_bssid()`, `get_beacon_interval()`, `is_client_associated_to_ap()`, `is_client_associated_to_ibss()`, and `is_IBSS_empty()`.
- CAM helpers: `invalidate_cam_all()`, `_write_cam()`, `_clear_cam_entry()`, `write_cam()`, `clear_cam_entry()`, `write_cam_cache()`, `clear_cam_cache()`, `rtw_camid_search()`, `rtw_camid_alloc()`, `rtw_camid_free()`, and `flush_all_cam_entry()`.
- QoS and HT helpers: `WMM_param_handler()`, `WMMOnAssocRsp()`, `HT_caps_handler()`, `HT_info_handler()`, `HTOnAssocRsp()`, `ERP_IE_handler()`, `VCS_update()`, and `update_ldpc_stbc_cap()`.
- Beacon/IOT/rate helpers: `rtw_check_bcn_info()`, `update_beacon_info()`, `support_short_GI()`, `Update_RA_Entry()`, `set_sta_rate()`, `update_IOT_info()`, `update_capinfo()`, `update_wireless_mode()`, `update_sta_basic_rate()`, and `update_sta_support_rate()`.
- ADDBA and timing helpers: `process_addba_req()`, `update_TSF()`, `correct_TSF()`, and `adaptive_early_32k()`.
- MAC ID helpers: `rtw_alloc_macid()` and `rtw_release_macid()`.

## Control Flow

Rate conversion starts from driver rate table values, maps them to 802.11 rates, marks mandatory basic rates, and masks MCS sets according to negotiated stream support. `networktype_to_raid_ex()` chooses a rate-adaptation ID from a station's wireless mode and bandwidth.

Operating channel setters update `mlmeextpriv` state and timestamp current-channel residency. `set_channel_bwmode()` computes center channel, applies channel/bandwidth/offset through HAL calls, and stores resulting operation state.

CAM management writes six 32-bit words per hardware entry, mirroring the write into `dvobj->cam_cache` under `cam_ctl->lock`. Allocation searches for existing entries by MAC/key ID, gives AP/ad-hoc group keys static IDs 0-3, otherwise allocates entries from 4 upward, and tracks use in a bitmap.

WMM association handling parses AP WMM parameters into hardware AC parameters. Without WMM it writes fallback EDCA values; with WMM it computes AIFS/CW/TXOP per AC, sets ACM control or software ACM masks, and optionally sorts AC order for strict Wi-Fi spec behavior.

HT handling intersects local and peer capabilities, updates AMPDU size/spacing, MCS sets, LDPC/STBC capability flags, and hardware AMPDU registers. Beacon updates can trigger WMM EDCA updates, bandwidth changes, ERP state, and VCS changes.

`rtw_check_bcn_info()` validates that beacons from the current BSSID still match channel, SSID, privacy, WPA/WPA2 protocol, pairwise/group cipher, and 802.1X mode. It tolerates transient mismatch by counting failures over a one-second observation period before returning `_FAIL`.

## Dependencies

The file depends on `drv_types.h` and `hal_com_h2c.h`, along with many driver macros for rates, wireless modes, IE IDs, HT fields, CAM sizes, security bits, and MLME states. It calls HAL register accessors such as `rtw_hal_set_hwreg()`, `SetHwReg8723B()`, and channel/bandwidth setters. It also uses IE parsing helpers, WPA/WPA2 parsers, station lookup, rate-mask work commands, beacon update/report functions, and kernel spinlocks/list utilities.

Several decisions are based on shared state in `mlme_priv`, `mlme_ext_priv`, `mlme_ext_info`, `xmit_priv`, `registry_priv`, `sta_priv`, `dvobj_priv`, and `cam_ctl_t`.

## Integration Points

- Security key installation uses CAM allocation/write/clear helpers from this file.
- `rtw_security.c` relies on CAM key state indirectly for hardware encryption/decryption paths.
- `rtw_xmit.c` uses WMM state, ACM masks, protection/VCS state, and station rate fields affected here.
- Association and beacon receive paths call WMM, HT, ERP, beacon, and IOT handlers after parsing management frames.
- HAL coexistence and rate adaptation depend on updated channel, bandwidth, RA IDs, and station MAC IDs.
- AP-mode beacon maintenance uses TIM/WMM/ERP updates produced by this utility layer.

## Risks

- CAM allocation mixes static group-key entries and dynamic pairwise/group entries; wrong station/null handling can overwrite or leak key entries.
- `write_cam_cache()` and `clear_cam_cache()` do not range-check `id`; callers must ensure `id < TOTAL_CAM_ENTRY`.
- Beacon validation performs many pointer operations over variable IEs; malformed or truncated IE data can expose parser bugs if length checks are incomplete.
- `rtw_check_bcn_info()` may disconnect after repeated mismatches, so false positives in channel/security parsing can cause unnecessary link loss.
- WMM/HT register programming depends on correct endian conversion and AC mapping; errors directly affect throughput and QoS.
- IOT vendor detection and workaround logic can become stale because it depends on OUIs and vendor-specific IEs.

## Test/Build Signals

Build signals include successful compilation with HAL register symbols, IE parser declarations, and rate/HT macros available. Sparse warnings around endian conversion in WMM/HT fields or CAM value packing are worth reviewing.

Runtime signals include correct CAM programming for WEP/WPA/WPA2 group and pairwise keys, stable reassociation/rekey behavior, WMM EDCA values matching AP parameters, HT bandwidth transitions on beacon updates, no unexpected disconnects from beacon checks, correct rate adaptation IDs per wireless mode, and successful ADDBA negotiation with reorder state initialized.
