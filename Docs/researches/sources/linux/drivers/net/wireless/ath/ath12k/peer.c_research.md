# Research: sources/linux/drivers/net/wireless/ath/ath12k/peer.c

## Purpose

This file manages ath12k peer lifecycle around firmware WMI commands and data-path peer mappings. It creates and deletes link peers, waits for DP peer map/unmap events and firmware delete completion, handles MLO link-peer deletion, allocates MLO peer IDs, and maintains an address rhashtable for link stations.

## Important APIs/Data Structures

- `ath12k_peer_create()` sends a WMI peer-create command, waits for DP mapping, populates `struct ath12k_dp_link_peer`, and assigns it to DP hardware state.
- `ath12k_peer_delete()` unassigns the DP peer, sends WMI peer-delete, waits for unmap/delete completion, and decrements peer count.
- `ath12k_peer_mlo_link_peers_delete()` deletes all MLO link peers before waiting for completions, matching firmware expectations.
- `ath12k_peer_cleanup()` removes stale DP peers for a vdev.
- `ath12k_link_sta_rhash_*()` initialize, add, remove, destroy, and look up link stations by MAC address.
- `ath12k_peer_ml_alloc()` allocates an MLO peer ID from `ah->free_ml_peer_id_map`.

## Control Flow

Create flow checks peer capacity and duplicate DP peer state under `dp_lock`, sends `ath12k_wmi_send_peer_create_cmd()`, waits up to three seconds for a DP peer map event, then fills DP peer fields such as pdev index, station pointer, AST data, link ID, ML ID, ML address, primary-link flag, and MLO status. If the mapped peer cannot be found after the wait, it sends a delete command and waits for cleanup before returning `-ENOENT`.

Delete flow first unassigns the DP link peer, reinitializes `peer_delete_done`, sends `ath12k_wmi_send_peer_delete_cmd()`, waits for DP peer disappearance and firmware completion, then decrements `ar->num_peers`.

MLO delete flow sends delete commands for all valid link peers first, while also cleaning DP peer state, then loops again to wait for each delete completion and decrement per-radio peer counts. The rhashtable flow is protected by `ab->base_lock`.

## Dependencies

- ath12k core, DP peer helpers, WMI peer commands, debug/debugfs headers, and MLO station/vif structures.
- mac80211 station/vif types and wiphy locking; peer create/delete assert the wiphy lock.
- Kernel completions, wait queues, spinlocks, rhashtable, and bitmaps.

## Integration Points

- MAC station-state transitions call peer create/delete during association, disassociation, and link changes.
- DP RX/TX peer mapping events wake `ab->peer_mapping_wq`, which this file waits on.
- WMI firmware responses complete `ar->peer_delete_done`.
- MLO station management uses ML peer IDs and link-peer metadata stored on DP peer objects.
- Debug paths can observe stale peer cleanup warnings and rhashtable behavior.

## Risks

- Peer creation spans WMI and DP asynchronous events; a lost map/unmap event causes a timeout and may leave firmware/host state inconsistent.
- Locking is strict: DP peer lists require `dp_lock`, station rhashtable requires `base_lock`, and public peer lifecycle calls assert the wiphy lock.
- `ar->num_peers` must stay balanced across normal delete, cleanup, create failure unwind, and MLO multi-link delete.
- MLO delete intentionally sends all delete commands before waiting; changing this sequence can violate firmware expectations.

## Test/Build Signals

- Build signal: DP peer helpers, WMI peer commands, MLO station/vif fields, and rhashtable parameters compile together.
- Runtime signal: association creates peers, peer map events arrive within three seconds, disassociation deletes peers, and `peer_delete_done` completes.
- MLO signal: multi-link stations create link peers with valid ML IDs and delete all link peers without stale DP entries.
- Failure signal: warnings about stale peers, duplicate peers, peer-map timeouts, or delete-response timeouts point to integration issues.
