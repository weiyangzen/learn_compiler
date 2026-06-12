# Research: sources/linux/drivers/net/wireless/ath/ath11k/reg.c

## Purpose
This file implements ath11k regulatory-domain handling. It registers a self-managed wiphy notifier, sends user country changes to firmware, converts firmware regulatory channel-list events into cfg80211 regdomains, intersects new rules with default firmware rules when needed, updates firmware scan channel lists from cfg80211 channels, handles ETSI weather radar CAC splitting, and frees stored regulatory state.

## Important APIs/Data Structures
Public functions are `ath11k_reg_init`, `ath11k_reg_reset_info`, `ath11k_reg_free`, `ath11k_regd_update_work`, `ath11k_regd_update_chan_list_work`, `ath11k_reg_build_regd`, `ath11k_regd_update`, `ath11k_reg_update_chan_list`, `ath11k_reg_ap_pwr_convert`, `ath11k_reg_handle_chan_list`, and `ath11k_reg_set_cc`.

Static helpers map firmware DFS and regulatory flags to cfg80211 flags, intersect regulatory rules, adjust bandwidths, split ETSI weather radar ranges, detect world alpha2 values, and derive the current vdev type. The fallback `ath11k_world_regd` supplies a minimal world domain when firmware does not provide a default.

## Control Flow
`ath11k_reg_init` marks the wiphy self-managed and installs the notifier. The notifier ignores driver-originated updates except to send a fresh firmware channel list, accepts user country hints only when dynamic hints are enabled, avoids duplicate country changes, sends either current-country or init-country WMI commands, stops 11d scanning, and marks user-set regulatory state.

Firmware channel-list handling validates status and pdev index, skips redundant defaults, decides whether to intersect with the default regdomain, builds a cfg80211 regdomain from 2/5/6 GHz firmware rules, stores it as default or new regd, and queues regdomain update work. Channel-list update work waits for 11d or hardware scans to complete before sending scan channel lists to firmware.

## Dependencies
The implementation depends on cfg80211 regulatory APIs, mac80211 wiphy state, rtnetlink/RCU regulatory access, ath11k WMI regulatory structures and country commands, ath11k MAC 11d scan helpers, workqueues, spinlocks, completions, and hardware parameters such as `current_cc_support`, `single_pdev_only`, and 6 GHz rule support in firmware events.

## Integration Points
WMI regulatory events call `ath11k_reg_handle_chan_list`. mac80211/cfg80211 invokes the notifier for user and driver regulatory changes. MAC initialization calls `ath11k_reg_init`. Core teardown calls `ath11k_reg_free`. Firmware channel availability is synchronized back to firmware with `ath11k_wmi_send_scan_chan_list_cmd`.

## Risks
Regdomain construction allocates variable-sized objects under atomic contexts and must free nested firmware rule arrays through `ath11k_reg_reset_info`. Intersecting assumes a default regdomain exists for the phy. 6 GHz rules are selected by vdev type and AP power type, but the file notes that concurrent interfaces on one `ath11k` cannot yet maintain separate regdomain groups. Failed host processing after firmware accepted a country change has only a TODO fallback, risking firmware/host regulatory divergence.

## Test/Build Signals
Build requires cfg80211 regulatory and ath11k WMI support. Runtime validation includes initial default regdomain application, user country changes, current-country versus init-country command paths, 2/5/6 GHz rule conversion, PSD and NO_HE flag mapping, ETSI weather radar CAC splitting, channel-list updates after scan completion, recovery-time default-regd skipping, and cleanup without regulatory rule leaks.
