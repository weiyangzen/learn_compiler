# Research: sources/linux/net/wireless/scan.c

## Purpose
`scan.c` implements cfg80211 scan result handling: active scan dispatch/completion, scheduled scan notifications, BSS cache lifetime, BSS lookup/update/refcounting, MBSSID/nontransmitted BSSID expansion, 6 GHz co-located AP discovery, MLO per-link BSS synthesis, IE defragmentation/merging, and wireless extensions scan compatibility. It is the central bridge between driver-reported scan frames and the kernel/userspace view of `struct cfg80211_bss`.

## Important APIs/Data Structures
- Global `bss_entries_limit` bounds per-wiphy BSS cache growth; `IEEE80211_SCAN_RESULT_EXPIRE` defines normal scan-result aging.
- Core BSS helpers include `cfg80211_inform_bss_data()`, `cfg80211_inform_bss_frame_data()`, `__cfg80211_get_bss()`, `cfg80211_ref_bss()`, `cfg80211_put_bss()`, `cfg80211_unlink_bss()`, `cfg80211_bss_iter()`, `cfg80211_bss_flush()`, and `cfg80211_update_assoc_bss_entry()`.
- IE helpers include `cfg80211_is_element_inherited()`, `cfg80211_find_elem_match()`, `cfg80211_find_vendor_elem()`, `cfg80211_gen_new_ie()`, `cfg80211_merge_profile()`, and `cfg80211_defragment_element()`.
- 6 GHz/RNR helpers include `cfg80211_iter_rnr()`, `cfg80211_parse_colocated_ap()`, `cfg80211_free_coloc_ap_list()`, `cfg80211_get_6ghz_power_type()`, and internal `cfg80211_scan_6ghz()`.
- Internal state revolves around `struct cfg80211_registered_device` (`bss_list`, `bss_tree`, `bss_lock`, `scan_req`, `int_scan_req`, `sched_scan_req_list`) and `struct cfg80211_internal_bss`, whose public member is `struct cfg80211_bss`.
- `struct cfg80211_inform_single_bss_data` normalizes raw driver scan input before insertion; `enum BSS_SOURCE_*` distinguishes direct, MBSSID-derived, and STA-profile-derived BSSes.

## Control Flow
- Scan dispatch starts in `cfg80211_scan()`. If split 6 GHz scanning is disabled, it forwards the request to `rdev_scan()`. If enabled, it first scans non-6 GHz channels, then `___cfg80211_scan_done()` may launch `cfg80211_scan_6ghz()` for the second part.
- `cfg80211_scan_6ghz()` builds an internal scan request from the original request plus RNR-derived co-located AP metadata. It filters by supported 6 GHz HE capability, allowed channels, SSID/BSSID constraints, PSC policy, and channel flags.
- Driver completion enters `cfg80211_scan_done()`, stores `struct cfg80211_scan_info`, preserves first-part TSF for split scans, and queues `__cfg80211_scan_done()`. Final completion notifies SME before userspace scan events, optionally flushes older BSS entries, sends nl80211/wext events, and frees scan requests.
- BSS insertion flows through `cfg80211_inform_bss_frame_data()` or `cfg80211_inform_bss_data()` into `cfg80211_inform_single_bss_data()`, which validates channel/signal/power-type, allocates IE storage, and calls `__cfg80211_bss_update()` under `bss_lock`.
- `__cfg80211_bss_update()` updates an existing RB-tree match or allocates a new BSS, handling hidden SSID beacon/probe grouping, nontransmitted/transmitted BSS refcounts, cache eviction, list/tree insertion, and generation updates.
- MBSSID parsing generates per-nontransmitted BSS IEs with `cfg80211_gen_new_ie()` and inserts them as `BSS_SOURCE_MBSSID`. MLO parsing defragments Basic Multi-Link Elements, matches links through RNR, and synthesizes per-link `BSS_SOURCE_STA_PROFILE` records.
- Scheduled scan result/stopped entry points find request IDs under RCU/wiphy locking, queue result work, flush BSS entries when requested, send nl80211 scheduled scan events, and remove stopped requests.
- When `CONFIG_CFG80211_WEXT` is enabled, SIWSCAN/GIWSCAN paths translate wireless extensions requests/results to cfg80211 scan requests and event streams.

## Dependencies
- Kernel infrastructure: lists, rbtrees, RCU, spin locks, workqueues, module parameters, KUnit visibility exports, sk_buffs in tests, jiffies, and allocation APIs.
- Wireless/cfg80211 APIs: `net/cfg80211.h`, nl80211 event builders, regulatory hints, wext compatibility helpers, 802.11 element iteration macros, channel/frequency helpers, and driver ops wrappers from `rdev-ops.h`.
- SME integration depends on `cfg80211_sme_scan_done()` so connection attempts can consume scan results before user-visible scan completion.

## Integration Points
- Drivers call `cfg80211_scan_done()`, `cfg80211_sched_scan_results()`, `cfg80211_sched_scan_stopped*()`, and `cfg80211_inform_bss_*()` to publish scan and BSS state.
- Userspace observes scan start/done/results via nl80211 and, conditionally, wireless extensions.
- SME (`sme.c`) uses `cfg80211_get_bss()`/`cfg80211_put_bss()` and scan completion callbacks to drive software connect state.
- PM/sysfs code ages BSS timestamps across suspend through `cfg80211_bss_age()`.
- KUnit tests in `tests/scan.c` and `tests/fragmentation.c` exercise exported-for-testing IE generation, defragmentation, co-located AP parsing, and BSS informing.

## Risks
- BSS lifetime is subtle: `hidden_beacon_bss`, `transmitted_bss`, list membership, RCU IE pointers, and explicit holds all interact with manual refcounting under `bss_lock`.
- IE parsing handles attacker-controlled beacon/probe data. Length validation, fragment boundaries, profile continuation, and MLE in-place defragmentation are high-risk areas.
- 6 GHz and MLO filtering relies on spec-specific bits; incorrect RNR/MLE interpretation can expose unusable BSS entries or hide usable links.
- Split scan request ownership is complex because `scan_req` and `int_scan_req` swap across driver calls and completion phases.
- WEXT result generation walks cached BSS state while formatting bounded user buffers, so error propagation and RCU unlock paths must remain precise.

## Test/Build Signals
- Built when cfg80211 wireless networking is enabled; WEXT portions require `CONFIG_CFG80211_WEXT`.
- KUnit-visible exports are covered by `CONFIG_CFG80211_KUNIT_TEST` through tests for IE generation, defragmentation, BSS informing, MLO STA profile parsing, and 6 GHz co-located AP parsing.
- Useful runtime signals include nl80211 scan done/results events, scheduled scan events, WARN_ON/WARN_ONCE corruption checks around BSS list/tree accounting, and KUnit suite names `cfg80211-ie-generation`, `cfg80211-inform-bss`, `cfg80211-scan-6ghz`, and `cfg80211-element-defragmentation`.
