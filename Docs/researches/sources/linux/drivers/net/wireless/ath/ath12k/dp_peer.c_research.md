# Research: sources/linux/drivers/net/wireless/ath/ath12k/dp_peer.c

## Purpose
`dp_peer.c` manages datapath peer state for ath12k. It maintains per-link peers received from firmware map events, global datapath peers used by peer-ID lookup, MLO link associations, address rhashtable lookup, and datapath peer statistics access/reset.

## Important APIs/data structures
The central objects are `struct ath12k_dp_link_peer` and `struct ath12k_dp_peer`. Exported lookup APIs include address, vdev/address, pdev/address, AST hash, and peer-id variants. Lifecycle APIs include `ath12k_dp_link_peer_map_event()`, `ath12k_dp_link_peer_unmap_event()`, `ath12k_dp_peer_create()`, `ath12k_dp_peer_delete()`, `ath12k_dp_link_peer_assign()`, and `ath12k_dp_link_peer_unassign()`. The file also initializes and destroys the address rhashtable.

## Control flow
Firmware peer map events create or update `ath12k_dp_link_peer` entries under `dp->dp_lock`, attach optional RX stats, add them to `dp->peers`, and wake `peer_mapping_wq`. Unmap events find by link or ML peer ID and free the link peer. Separate `dp_peer` creation adds a global peer under `dp_hw->peer_lock`; assignment then connects link peer to global peer, populates RCU peer tables, records link mapping, and inserts into the address rhashtable. Unassignment reverses these pointers and synchronizes RCU.

## Dependencies
The file includes `core.h`, `dp_peer.h`, `debug.h`, and `debugfs.h`. It uses kernel spinlocks, mutexes, rhashtable, RCU, wait queues, EWMA RSSI, and mac80211 STA objects.

## Integration points
RX delivery, monitor stats, PN/reorder setup, and debugfs stats all depend on the peer lookup tables maintained here. MLO behavior is represented by `ml_id`, `hw_links`, `link_peers`, `primary_link`, and `hw_link_id`, which other datapath code uses to resolve per-link state.

## Risks
Lock ordering between `dp->dp_lock` and `dp_hw->peer_lock`, RCU pointer lifetime, and rhashtable replacement during roaming/split-PHY scenarios are the main risks. `ath12k_dp_link_peer_free()` removes a link peer from the list and frees RX stats but does not visibly remove rhashtable entries itself, so callers must unassign/delete in the correct order.

## Test/build signals
Useful signals include peer map/unmap logs, successful wait queue wakeups during association, no stale peer-id lookups after disconnect, MLO link ID correctness in RX status, and lockdep/RCU warnings during stress association and roaming tests.
