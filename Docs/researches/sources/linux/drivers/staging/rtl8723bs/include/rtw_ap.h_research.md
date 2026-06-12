# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_ap.h

## Purpose
Declares AP-mode management APIs for beacon updates, associated-station handling, ACLs, security keys, and AP start/stop lifecycle.

## Important APIs/Data Structures
AP lifecycle functions include `init_mlme_ap_info`, `free_mlme_ap_info`, `start_bss_network`, `start_ap_mode`, and `stop_ap_mode`. Station functions include `add_ratid`, `expire_timeout_chk`, `update_sta_info_apmode`, `associated_clients_update`, `bss_cap_update_on_sta_join`, `bss_cap_update_on_sta_leave`, `sta_info_update`, `ap_sta_info_defer_update`, `ap_free_sta`, and `rtw_sta_flush`. Beacon and configuration APIs include `update_beacon`, `rtw_check_beacon_data`, `rtw_ap_restore_network`, `rtw_set_macaddr_acl`, `rtw_acl_add_sta`, `rtw_acl_remove_sta`, and key setters for pairwise, group, and WEP keys. `update_bmc_sta` is declared after the header guard.

## Control Flow
AP mode initializes MLME AP state, validates beacon data, starts the BSS, updates beacons as IE/capability state changes, accepts or rejects stations through ACL and association handling, installs keys, updates rate adaptation, and ages out inactive stations. Stop/flush paths remove associated stations and AP state.

## Dependencies
Depends on `struct adapter`, `struct sta_info`, and station/security data from `sta_info.h` and `rtw_security.h`.

## Integration Points
Works with `rtw_mlme_ext.h` management-frame handlers, `sta_info.h` station table, `rtw_cmd.h` beacon commands, `ioctl_cfg80211.h` station indications, and HAL key/CAM programming.

## Risks
The `update_bmc_sta` declaration is outside the include guard, so repeated includes can still see it but may surprise maintainers. AP key installation and ACL logic are security-sensitive. Beacon IE updates can race with TX beacon generation.

## Test/Build Signals
Runtime signals include AP start, beacon transmission, station association/disassociation, ACL enforcement, group/pairwise key install, and inactive-station expiry.
