# Research: sources/linux/drivers/net/wireless/ath/ath11k/reg.h

## Purpose
This header declares ath11k regulatory APIs and firmware DFS-region identifiers. It is the public interface for initializing regulatory handling, building/applying regulatory domains, updating firmware channel lists, processing WMI channel-list events, and freeing stored regulatory state.

## Important APIs/Data Structures
`enum ath11k_dfs_region` lists firmware DFS domains: unset, FCC, ETSI, MKK, CN, KR, MKK_N, and undefined. `ATH11K_REG_PHY_BITMAP_NO11AX` marks firmware PHY bitmaps that disable 802.11ax/HE.

Declared functions include `ath11k_reg_init`, `ath11k_reg_reset_info`, `ath11k_reg_free`, `ath11k_regd_update_work`, `ath11k_regd_update_chan_list_work`, `ath11k_reg_build_regd`, `ath11k_regd_update`, `ath11k_reg_update_chan_list`, `ath11k_reg_ap_pwr_convert`, `ath11k_reg_handle_chan_list`, and `ath11k_reg_set_cc`.

## Control Flow
The header defines the regulatory call surface used during MAC initialization, WMI regulatory event processing, user country updates, channel-list synchronization, workqueue callbacks, and teardown. The implementation in `reg.c` performs the actual notifier and workqueue logic.

## Dependencies
It includes Linux kernel and cfg80211 regulatory headers, forward-declares `struct ath11k_base` and `struct ath11k`, and references WMI regulatory types such as `struct cur_regulatory_info`, `enum wmi_vdev_type`, and `enum wmi_reg_6ghz_ap_type` through includes in users.

## Integration Points
MAC setup calls the init routine to register cfg80211 notifier behavior. WMI event handlers call `ath11k_reg_handle_chan_list`. Core teardown calls `ath11k_reg_free`. Country-setting paths call `ath11k_reg_set_cc` or build regdomains through `ath11k_reg_build_regd`.

## Risks
The DFS enum values and PHY bitmap flags must match firmware. The APIs pass ownership-sensitive regulatory structures and dynamically allocated rule arrays; callers must pair event processing with `ath11k_reg_reset_info` or final cleanup. Workqueue function declarations require the containing `struct ath11k` work items to remain alive.

## Test/Build Signals
Compile coverage should include MAC, WMI, and core teardown users. Runtime tests should exercise firmware channel-list events, user country hints, 6 GHz AP power conversion, regulatory domain application through cfg80211, channel-list updates to firmware, and cleanup of default/new regdomain arrays.
