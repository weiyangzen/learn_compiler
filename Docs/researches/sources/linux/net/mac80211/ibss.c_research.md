# Research: sources/linux/net/mac80211/ibss.c

## Purpose

`ibss.c` implements mac80211 Independent Basic Service Set (ad hoc) mode. It manages IBSS creation, discovery, joining, merging, probe response/beacon template generation, peer station insertion and expiry, management frame handling, channel switch handling, scan integration, and leave/disconnect cleanup.

## Important APIs/Data Structures

- `ieee80211_ibss_join()` accepts cfg80211 IBSS parameters and initializes `sdata->u.ibss`.
- `ieee80211_ibss_leave()` tears down IBSS state, frees custom IEs, deletes timers, and purges queued frames.
- `ieee80211_ibss_work()` is the main work handler for incomplete stations and the IBSS search/joined state machine.
- `ieee80211_ibss_rx_queued_mgmt()` dispatches queued IBSS management frames.
- `ieee80211_ibss_rx_no_sta()` creates deferred incomplete station entries for data received from unknown IBSS peers.
- `ieee80211_ibss_csa_beacon()` and `ieee80211_ibss_finish_csa()` rebuild probe response/beacon templates around channel switch state.
- `struct ieee80211_if_ibss` holds IBSS mode state: timer, BSSID/SSID, channel definition, fixed-channel/BSSID flags, custom IE, HT override masks, incomplete station list, and MLME state.
- `struct beacon_data` stores the generated IBSS probe response/beacon template.

## Control Flow

Joining starts in `ieee80211_ibss_join()`. It validates unsupported frequency offsets, DFS requirements, channel combinations, fixed BSSID/channel flags, privacy/control-port options, custom IEs, HT overrides, and requested SSID. It sets the state to `IEEE80211_IBSS_MLME_SEARCH`, records the join request time, applies IBSS HT operation defaults, initializes link SMPS/RX-chain state, and queues interface work.

In search state, `ieee80211_sta_find_ibss()` checks for active peers, searches cfg80211 BSS cache by SSID, privacy, fixed BSSID, and fixed channel, and joins a matching IBSS if found. With fixed BSSID and fixed channel it creates the IBSS immediately. Otherwise it schedules an IBSS scan, or creates a new IBSS after the join timeout.

IBSS creation generates a random locally administered BSSID unless fixed, sets privacy capability, and calls `__ieee80211_sta_join_ibss()` as creator. Joining an existing BSS derives channel definition and basic rates from scan results before calling the same internal join helper.

`__ieee80211_sta_join_ibss()` is the central transition into joined state. It resets TSF, flushes stations if changing BSSID, leaves any previous IBSS in the driver, validates beaconing permissions and DFS handling, acquires a channel context, builds the probe response/beacon template, updates BSS configuration fields, sets ERP/WMM/SSID/IBSS flags, calls `drv_join_ibss()`, notifies BSS changes, informs cfg80211 about the BSS, starts carrier, reports `cfg80211_ibss_joined()`, and arms the merge timer.

In joined state, `ieee80211_sta_merge_ibss()` expires inactive stations, avoids scans when a recent scan completed, peers are active, or channel is fixed, and otherwise starts a scan for a same-SSID IBSS to merge with. Beacon/probe response RX updates BSS info, updates peer rates/capabilities, processes CSA, and merges into a peer IBSS when its TSF is higher and BSSID is not fixed.

Management RX dispatch handles probe requests by replying from the generated template, beacons/probe responses by parsing elements and updating BSS/merge state, open-system auth by replying, deauth by destroying the peer station, and spectrum management action frames by parsing CSA elements.

Channel switch processing validates parsed CSA against current IBSS channel capabilities, regulatory beaconing permission, DFS control requirements, and hardware channel-switch support. Valid CSA requests invoke `ieee80211_channel_switch()` and mark radar when relevant; invalid/unhandled CSA queues connection-drop work, disconnects, purges queues, and schedules a scan.

Leaving clears `ssid_len`, disconnects, zeroes BSSID, frees custom IE and HT override state, waits for RCU, purges queued management frames, and synchronously deletes the IBSS timer.

## Dependencies

- Includes `ieee80211_i.h`, `driver-ops.h`, and `rate.h`.
- Uses cfg80211 BSS cache, scan, regulatory, DFS, CSA, and IBSS notification APIs.
- Uses driver operations `drv_reset_tsf()`, `drv_join_ibss()`, `drv_leave_ibss()`, `drv_tx_last_beacon()`, and `drv_get_tsf()`.
- Uses HT/VHT helpers declared in `ieee80211_i.h`, including `ieee80211_apply_htcap_overrides()`, `ieee80211_ht_cap_ie_to_sta_ht_cap()`, and VHT capability/channel helpers.
- Uses station management APIs (`sta_info_alloc`, `sta_info_insert_rcu`, `sta_info_flush`, `sta_info_destroy_addr`, rate-control initialization) and channel context APIs.
- Uses timers, `wiphy_work`, RCU, spinlocks, SKBs, and mac80211 management frame builders/transmitters.

## Integration Points

- Public IBSS prototypes are declared in `ieee80211_i.h`.
- Interface setup calls `ieee80211_ibss_setup_sdata()` to initialize the timer, incomplete station list, lock, and CSA drop work.
- Scan completion calls `ieee80211_ibss_notify_scan_completed()` to update ad hoc interfaces.
- RX paths queue management frames for `ieee80211_ibss_rx_queued_mgmt()` and unknown-station data for `ieee80211_ibss_rx_no_sta()`.
- Channel switch finalization code calls `ieee80211_ibss_finish_csa()` and beacon update paths call `ieee80211_ibss_csa_beacon()`.
- HT report state depends on `ht.c`, and shared structural definitions come from `ieee80211_i.h`.

## Risks

- IBSS join/merge is highly stateful; inconsistent `ssid_len`, BSSID, `ibss_joined`, carrier, or `presp` state can cause work to run after leave or report stale state to cfg80211/driver.
- `presp` is RCU-published and freed with `kfree_rcu`; readers must dereference under the expected protection.
- CSA handling intentionally disconnects on unsupported or invalid switches; regulatory or DFS misclassification can drop otherwise viable networks.
- Station insertion has both immediate RCU insertion and deferred incomplete insertion paths; races are handled by returning existing stations, but station cap/rate state can still change asynchronously from beacons.
- The file enforces a hard `IEEE80211_IBSS_MAX_STA_ENTRIES` limit of 128 and currently does not evict least-recently-used entries.
- Fixed-channel/fixed-BSSID options strongly affect scan and merge behavior; tests must cover both dynamic and fixed modes.

## Test/Build Signals

- Build coverage should catch signature drift with cfg80211 IBSS/CSA APIs, station APIs, and channel context helpers.
- Runtime tests should cover creating an IBSS, joining an existing same-SSID IBSS, merging based on higher TSF, fixed BSSID/channel behavior, leaving, and rejoining.
- Management frame tests should cover probe request responses, open authentication response, deauth peer removal, beacon/probe response rate and HT/VHT updates, and malformed IE handling.
- CSA tests should cover valid switches, identical-channel CSA ignore, unsupported channel disconnect, DFS-without-userspace-control disconnect, and beacon template rebuild.
- Scan/timer behavior can be observed through join timeout creation, merge interval scans, and `last_scan_completed` updates.
