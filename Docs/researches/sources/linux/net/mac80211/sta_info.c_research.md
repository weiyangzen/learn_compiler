# Research: sources/linux/net/mac80211/sta_info.c

## Purpose
`sta_info.c` implements mac80211 station object lifetime, lookup, insertion/removal, state transitions, power-save delivery, statistics export, airtime accounting, aggregation cleanup, and multi-link station link management. It is the core owner of `struct sta_info` instances once they are inserted into mac80211's RCU-protected station hash/list.

## Important APIs/data structures
- `sta_info_alloc()`, `sta_info_alloc_with_link()`, `sta_info_insert()`, `sta_info_insert_rcu()`, `__sta_info_destroy()`, `sta_info_destroy_addr()`, and `__sta_info_flush()` form the allocation/insertion/destruction API.
- `sta_info_hash_lookup()`, `sta_info_get()`, `sta_info_get_bss()`, `sta_info_get_by_addrs()`, `link_sta_info_get_bss()`, `ieee80211_find_sta_by_ifaddr()`, and `ieee80211_find_sta()` provide RCU lookups.
- `sta_info_move_state()` enforces `IEEE80211_STA_NONE/AUTH/ASSOC/AUTHORIZED` transition rules and notifies drivers with `drv_sta_state()`.
- Power-save APIs include `sta_info_recalc_tim()`, `ieee80211_sta_ps_deliver_wakeup()`, `ieee80211_sta_ps_deliver_poll_response()`, `ieee80211_sta_ps_deliver_uapsd()`, `ieee80211_sta_block_awake()`, `ieee80211_sta_set_buffered()`, and `ieee80211_send_eosp_nullfunc()`.
- Stats APIs include `sta_set_sinfo()`, `sta_set_accumulated_removed_links_sinfo()`, `sta_get_expected_throughput()`, and `ieee80211_sta_last_active()`.
- Link-management APIs include `ieee80211_sta_allocate_link()`, `ieee80211_sta_free_link()`, `ieee80211_sta_activate_link()`, and `ieee80211_sta_remove_link()`.
- Internal structures include `sta_link_alloc`, rhashtable params for `local->sta_hash` and `local->link_sta_hash`, per-AC `ps_tx_buf`/`tx_filtered` queues, per-TID aggregation arrays, and removed-link stat accumulation.

## Control flow
Allocation initializes the default link, public `ieee80211_sta`, TXQs, rate control, fragment cache, per-AC airtime/AQL state, mandatory rates, mesh state when applicable, and initial flags. Insertion validates interface state and address uniqueness, blocks BA sessions temporarily, inserts into station/link hash tables, adds the station to `local->sta_list`, notifies the driver through sequential state callbacks, creates debugfs entries, sends `cfg80211_new_sta()`, and returns with an RCU read section for the `_rcu` variant.

Removal is two-phase. Part 1 blocks BA, tears down aggregation, synchronizes driver RX queues, removes link hash entries, removes the STA hash/list entry, cancels TDLS off-channel state, and calls pre-RCU driver removal. After `synchronize_net()`, part 2 moves state downward, frees keys, clears TIM, marks the station dead, notifies cfg80211/driver, destroys fragment/debugfs state, purges queues, cancels PS work, frees aggregation objects, and releases memory.

Power-save delivery recalculates TIM bits from filtered queues, software PS queues, driver-buffered TIDs, and TXQ-buffered TIDs. Wakeup delivery drains filtered and buffered queues into pending TX, while PS-Poll and uAPSD paths pick eligible ACs/TIDs, set MoreData/EOSP, ask drivers to release hardware-buffered frames when needed, or synthesize QoS null responses.

Statistics flow combines mac80211 counters, per-CPU RX stats, driver-supplied stats, rate-control throughput, link-specific stats, beacon information, ACK signal EWMA, TID stats, and removed-link accumulations into `station_info`.

## Dependencies
This file depends on Linux networking and kernel primitives (`sk_buff`, timers, workqueues, RCU, rhashtable, atomics, u64 stats), mac80211 internals from `ieee80211_i.h`, driver callbacks from `driver-ops.h`, rate control from `rate.h`, debugfs helpers, mesh helpers, WME/TID mapping, and cfg80211 notification APIs.

## Integration points
Drivers interact through exported APIs such as `ieee80211_find_sta*()`, `ieee80211_sta_block_awake()`, `ieee80211_sta_eosp()`, `ieee80211_sta_set_buffered()`, and `ieee80211_sta_register_airtime()`. mac80211 TX/RX/status paths consume station lookup, TIM, fast TX/RX, aggregation, and stat fields. TDLS teardown and channel-switch code relies on station flags such as `WLAN_STA_TDLS_PEER_AUTH` and `WLAN_STA_TDLS_OFF_CHANNEL`. cfg80211 receives new/delete station and station-info reports.

## Risks
Station lifetime is RCU-sensitive: callers must hold RCU or the wiphy mutex as required, and destruction depends on `synchronize_net()` between the two phases. TIM handling is subtle because software queues, driver-buffered TIDs, U-APSD ignored ACs, and AP link PS offload all affect whether the bit should be visible. Driver state transitions are allowed to fail only while moving upward; downward failures are warnings. Multi-link link activation/removal must keep `valid_links`, link hash entries, debugfs, driver state, and aggregate capabilities synchronized. Queue draining during teardown must not reorder PS-filtered frames relative to buffered frames.

## Test/build signals
The file exports multiple symbols used by drivers and other mac80211 objects, so compile coverage comes from mac80211 itself. Behavioral signals are indirect: KUnit MFP tests include `sta_info.h` and manipulate station flags; TDLS and status code use station APIs; station state, PS, and stats paths rely mostly on runtime driver/cfg80211 exercise rather than direct unit tests in the listed files.
