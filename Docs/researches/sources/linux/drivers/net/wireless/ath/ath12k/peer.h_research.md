# Research: sources/linux/drivers/net/wireless/ath/ath12k/peer.h

## Purpose

This header declares the ath12k peer-management API used by MAC, DP, and station/MLO code. It exposes peer create/delete/wait helpers, MLO link-peer deletion, ML peer ID allocation, and link-station address hash-table operations.

## Important APIs/Data Structures

- `ath12k_peer_create()`, `ath12k_peer_delete()`, `ath12k_peer_cleanup()`, and `ath12k_wait_for_peer_delete_done()` are the core peer lifecycle API.
- `ath12k_peer_mlo_link_peers_delete()` and `ath12k_peer_ml_alloc()` support multi-link peers.
- `ath12k_link_sta_rhash_tbl_init()`, `ath12k_link_sta_rhash_tbl_destroy()`, `ath12k_link_sta_rhash_add()`, `ath12k_link_sta_rhash_delete()`, and `ath12k_link_sta_find_by_addr()` manage address lookups for link station objects.
- `ath12k_peer_ml_find()` is declared for ML peer lookup by address and is implemented outside this file subset.

## Control Flow

MAC code calls create/delete helpers around station state transitions. DP and station code can add/delete link stations in the rhashtable as link station objects appear and disappear. MLO teardown uses the multi-link delete helper to coordinate firmware and DP state across links.

## Dependencies

- Includes `dp_peer.h`, which provides DP peer structures and related ath12k data-path definitions.
- Uses ath12k core radio, vif, station, link-station, WMI peer-create, and mac80211 station types by declaration from included driver headers.

## Integration Points

- MAC station handling is the primary caller.
- DP peer mapping/unmapping and rhashtable lookup are the primary consumers of the stored peer/link-station state.
- MLO support relies on ML peer lookup/allocation and multi-link deletion declarations.

## Risks

- The header exposes routines with implicit locking requirements from the implementation. Callers must hold the wiphy lock for lifecycle operations and `base_lock` for rhashtable operations.
- Peer APIs bridge asynchronous WMI and DP state; callers should treat nonzero returns as partial-failure risks that may require cleanup.

## Test/Build Signals

- Build signal: MAC and DP code can include this header without circular dependencies.
- Runtime signal: station add/remove, MLO link changes, and link-station address lookup work without stale or duplicate peer warnings.
