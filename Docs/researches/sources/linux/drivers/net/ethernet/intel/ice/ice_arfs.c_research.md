# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_arfs.c

## Purpose
This file implements accelerated Receive Flow Steering for the ice driver when `CONFIG_RFS_ACCEL` is enabled. It tracks flow-to-queue steering requests from the networking stack, converts supported TCP/UDP IPv4/IPv6 flows into Flow Director filters, synchronizes pending software entries to hardware, expires stale entries, and manages aRFS resources.

## Important APIs/Data Structures
- `ice_is_arfs_active()` checks whether the PF VSI has an allocated aRFS hash table.
- `ice_is_arfs_using_perfect_flow()` reports whether active aRFS filters exist for a Flow Director perfect-filter type.
- `ice_arfs_update_active_fltr_cntrs()` maintains atomic active counts per TCP/UDP IPv4/IPv6 flow type.
- aRFS entries use `struct ice_arfs_entry` from `ice_arfs.h`, which embeds `struct ice_fdir_fltr`, an hlist node, activation time, flow ID, and state.
- Temporary add work uses `struct ice_arfs_entry_ptr`; delete work reuses the entry node after unlinking it from the main table.
- Public entry points are `ice_rx_flow_steer()`, `ice_sync_arfs_fltrs()`, `ice_init_arfs()`, `ice_clear_arfs()`, `ice_set_cpu_rx_rmap()`, `ice_remove_arfs()`, and `ice_rebuild_arfs()`.

## Control Flow
- `ice_rx_flow_steer()` validates skb support, dissects flow keys, rejects encapsulated, fragmented IPv4, non-TCP/UDP, and unsupported perfect-filter flows, hashes into the aRFS table, updates an existing entry or builds a new inactive entry, and schedules the service task.
- `ice_sync_arfs_fltrs()` walks all aRFS buckets under the VSI aRFS spinlock, collects inactive entries to add and expired active entries to delete, then performs Flow Director writes outside the lock.
- Add processing programs hardware filters and increments active counters on success. Delete processing removes hardware filters, decrements counters on success, unlinks entries, and frees them.
- Expiration uses `rps_may_expire_flow()` for all flows and a five-second activation window for UDP filters.
- Init allocates the hlist table, active counters, last filter ID counter, initializes bucket heads and spinlock, and publishes the table. Clear frees all entries and backing allocations.

## Dependencies
The file depends on `ice.h`, Flow Director APIs and types through included headers, Linux RFS/RPS APIs from `<net/rps.h>`, flow dissector helpers, skb hash APIs, atomic counters, hlist primitives, spinlocks, jiffies, and netdev CPU rmap support.

## Integration Points
The networking stack calls `ice_rx_flow_steer()` through the netdev RFS acceleration hook. The ice service task calls `ice_sync_arfs_fltrs()` to push pending changes to Flow Director. Flow Director code queries `ice_is_arfs_using_perfect_flow()` to avoid conflicts with aRFS perfect filters. PF setup/teardown/reset paths call init, remove, and rebuild helpers.

## Risks
- Filter state transitions are split between locked table updates and unlocked hardware programming, so stale or failed hardware operations must be tolerated.
- The code decrements active counters when retargeting an active flow before the replacement filter is programmed; failed re-adds can leave hardware/software counts diverged from requested state.
- UDP expiration uses a time window in addition to RPS expiration, so busy or delayed service tasks affect lifetime.
- Memory allocation in flow steering uses `GFP_ATOMIC`; failures silently prevent acceleration.
- The table is PF-VSI-only; callers must not assume support for other VSI types.

## Test/Build Signals
Build signals require `CONFIG_RFS_ACCEL`, Flow Director types, and RPS APIs. Runtime signals include successful CPU rmap setup, non-error returns from `ndo_rx_flow_steer` for supported TCP/UDP IPv4/IPv6 flows, service-task programming of Flow Director filters, active counter changes by flow type, expiration/removal of stale filters, and clean reset rebuild without leaked entries.
