# Research: sources/linux/drivers/net/wireless/ath/ath11k/peer.c

## Purpose
This file manages ath11k peer lifetime and lookup state. It tracks firmware peer map/unmap events, creates and deletes firmware peers through WMI, maintains a base peer list plus rhashtables keyed by peer ID and MAC address, waits for asynchronous firmware mapping changes, and cleans stale peers during vdev teardown.

## Important APIs/Data Structures
Public functions include `ath11k_peer_map_event`, `ath11k_peer_unmap_event`, `ath11k_peer_find`, `ath11k_peer_find_by_addr`, `ath11k_peer_find_by_id`, `ath11k_peer_find_by_vdev_id`, `ath11k_peer_create`, `ath11k_peer_delete`, `ath11k_wait_for_peer_delete_done`, `ath11k_peer_cleanup`, `ath11k_peer_rhash_tbl_init`, `ath11k_peer_rhash_tbl_destroy`, and `ath11k_peer_rhash_delete`.

The key data structure is `struct ath11k_peer`, defined in `peer.h`, with list links, rhashtable heads, vdev/peer IDs, AST/hardware peer IDs, station pointer, key/TID state, security fields, and datapath setup flags.

## Control Flow
Firmware map events take `base_lock`, find or allocate a peer on the list, fill IDs and address, and wake `peer_mapping_wq`. Unmap events find by peer ID, remove from the list, free the peer, and wake waiters.

Peer creation first checks firmware peer capacity, handles same-MAC peers on other vdevs by removing old rhashtable entries, sends a WMI peer-create command, waits for the map event, adds the peer to both rhashtables, stores station metadata, initializes security state, and increments `num_peers`. If post-map setup fails, it sends a fallback peer delete. Peer delete removes the matching peer from rhashtables, sends WMI peer-delete, waits for unmap plus delete completion, and decrements `num_peers`.

## Dependencies
The implementation depends on ath11k core locks (`base_lock`, `tbl_mtx_lock`, `conf_mutex`), WMI peer create/delete commands, wait queues and completions, Linux rhashtable, Ethernet address helpers, mac80211 station state, datapath RX TID definitions, and HTT TCL metadata bitfields.

## Integration Points
MAC station and vdev management call create/delete/cleanup. Datapath RX/TX paths use peer lookup by ID or address. WMI/HTT event handlers call map/unmap callbacks. Security/key handling uses the peer fields protected by `ab->data_lock`, while `arsta->tcl_metadata` is prepared for TX classification after peer creation.

## Risks
The file has two synchronized peer indexes plus the list; failures or band-transition handling can temporarily remove rhashtable entries while the list entry remains. Correct lock ordering between `tbl_mtx_lock` and `base_lock` is important. Waits time out after three seconds unless crash flush is set. Deleting by address must verify vdev ID because multi-band transitions can create same-MAC peers on different vdevs.

## Test/Build Signals
Build requires WMI, datapath, mac80211, and rhashtable support. Runtime validation includes station association/disassociation, AP client churn, same-MAC band transition behavior, peer-map/unmap timeout handling, crash-flush recovery, stale peer cleanup on vdev teardown, and lookup correctness by peer ID and address under traffic.
