# Research: sources/linux/drivers/infiniband/core/cache.c

## Purpose

`cache.c` maintains the RDMA device port caches used by upper RDMA layers: GID tables, P_Key tables, subnet prefixes, LMC values, and port state. It also dispatches asynchronous cache-related device events after synchronizing cached data, and it exposes lookup/reference APIs for GID attributes and cached port properties.

## Important APIs and Data Structures

- `struct ib_pkey_cache` stores a cached P_Key table length and flexible `u16` table.
- `struct ib_update_work` wraps an `ib_event` for deferred cache or generic event processing on `ib_wq`.
- `union ib_gid zgid` is the exported all-zero GID sentinel.
- `enum gid_attr_find_mask` controls GID lookup matching by GID, netdevice, default status, and GID type.
- `enum gid_table_entry_state` distinguishes invalid, valid, and pending-delete GID entries.
- `struct roce_gid_ndev_storage` preserves a held `net_device` pointer for RCU-delayed release.
- `struct ib_gid_table_entry` holds a kref, delete work, `ib_gid_attr`, provider context, optional netdev storage, and state.
- `struct ib_gid_table` owns the per-port GID table, its mutex, rwlock, reserved default-GID bitmap, and flexible entry vector.

Primary exported APIs include:

- GID helpers: `ib_cache_gid_type_str()`, `rdma_is_zero_gid()`, `ib_cache_gid_parse_type_str()`.
- GID modification: `ib_cache_gid_add()`, `ib_cache_gid_del()`, `ib_cache_gid_del_all_netdev_gids()`, `ib_cache_gid_set_default_gid()`.
- GID lookup/reference: `rdma_query_gid()`, `rdma_find_gid()`, `rdma_find_gid_by_port()`, `rdma_find_gid_by_filter()`, `rdma_get_gid_attr()`, `rdma_put_gid_attr()`, `rdma_hold_gid_attr()`, `rdma_query_gid_table()`.
- GID metadata: `rdma_read_gid_hw_context()`, `rdma_read_gid_attr_ndev_rcu()`, `rdma_read_gid_l2_fields()`.
- Port cache APIs: `ib_get_cached_pkey()`, `ib_find_cached_pkey()`, `ib_get_cached_subnet_prefix()`, `ib_get_cached_lmc()`, `ib_get_cached_port_state()`.
- Event/lifecycle APIs: `ib_dispatch_event()`, `ib_cache_setup_one()`, `ib_cache_cleanup_one()`, and `ib_cache_release_one()`.

## Control Flow

GID table setup starts in `ib_cache_setup_one()`, which calls `gid_table_setup_one()`. That allocates one `ib_gid_table` per RDMA port, reserves default GID slots according to supported RoCE GID types, enables GID updates, and triggers a RoCE rescan. Then each port is initialized by `ib_cache_update()`.

Adding a GID flows through `ib_cache_gid_add()` into `__ib_cache_gid_add()`. It rejects zero GIDs, locks the per-port table, checks for an existing match and an empty slot with `find_gid()`, fills the caller's `ib_gid_attr`, and calls `add_modify_gid()`. `add_modify_gid()` deletes a valid old entry at the same index, skips zero GIDs for non-RoCE hardware reports, allocates an entry, optionally calls the provider `add_gid()` operation for RoCE, stores the entry as valid, and dispatches an `IB_EVENT_GID_CHANGE`.

Deleting a GID flows through `ib_cache_gid_del()` or `ib_cache_gid_del_all_netdev_gids()`. `del_gid()` marks the entry pending deletion, clears the slot immediately for non-RoCE protocols, calls provider `del_gid()` for RoCE-capable tables, detaches any netdev reference through RCU, and drops the entry kref.

GID lookup uses `table->rwlock` for atomic readers. Successful lookup increments the entry kref before returning an `ib_gid_attr`; callers must later call `rdma_put_gid_attr()`. Entry final release schedules work when references drop outside the table mutex, or frees directly when already locked.

P_Key and port property refresh happens in `ib_cache_update()`. It queries port attributes, optionally rebuilds non-RoCE GID entries from `device->ops.query_gid`, optionally allocates and fills a new P_Key cache via `ib_query_pkey()`, swaps cached values under `device->cache_lock`, logs link state changes, and invokes security cache updates for P_Key/GID changes.

Event handling is deferred. `ib_dispatch_event()` allocates `ib_update_work` in atomic context, chooses `ib_cache_event_task()` for cache-sensitive event types, otherwise `ib_generic_event_task()`, and queues work on `ib_wq`. Cache work updates the relevant cache pieces before dispatching the event to clients, except individual GID changes are already dispatched by GID modification paths.

Teardown uses `ib_cache_cleanup_one()` to disable GID updates, flush work, clean valid GID entries, and flush again for pending delete work. `ib_cache_release_one()` frees P_Key caches and releases GID tables after resources are no longer accessible.

## Dependencies

- Linux kernel primitives: mutexes, rwlocks, RCU, krefs, workqueues, flexible allocations, netdevice/VLAN helpers.
- RDMA core APIs and structures from `<rdma/ib_cache.h>` and `core_priv.h`.
- Provider callbacks: `device->ops.add_gid`, `device->ops.del_gid`, and `device->ops.query_gid`.
- RDMA helpers: `rdma_for_each_port()`, `rdma_is_port_valid()`, `rdma_protocol_roce()`, `rdma_protocol_iwarp()`, `rdma_cap_roce_gid_table()`, `roce_gid_type_mask_support()`, and `rdma_roce_rescan_device()`.
- Security/event integration: `ib_security_cache_change()`, `ib_dispatch_event_clients()`, and global workqueue `ib_wq`.
- Network stack helpers for deriving default GIDs, VLAN IDs, source MACs, and netdevice references.

## Integration Points

- Upper RDMA consumers use exported GID and P_Key lookup APIs during QP setup, address resolution, uverbs queries, and protocol-specific path construction.
- RoCE netdevice event handling updates the GID table through `ib_cache_gid_add()`, delete functions, and default GID setters.
- Low-level drivers trigger `ib_dispatch_event()` for asynchronous port, LID, P_Key, client reregister, and GID events.
- Provider GID hardware programming is integrated through `add_gid()` and `del_gid()` callbacks, with `rdma_read_gid_hw_context()` exposing provider context to callers that hold a GID reference.
- User-facing GID table queries are served by `rdma_query_gid_table()`, including port, index, GID type, and netdev ifindex.

## Risks

- GID entry lifetime is subtle: readers hold only rwlock while taking krefs; netdevice release is RCU-deferred; deletion can mark entries pending while references remain active.
- `rdma_read_gid_attr_ndev_rcu()` requires callers to hold RCU read lock for netdev use, and misuse can race netdevice teardown.
- `rdma_query_gid_table()` returns `-EINVAL` if the provided array is too small; callers must size `max_entries` against all valid GIDs.
- Default GID reservations are represented by a 32-bit bitmap, so only the first 32 indices can be marked default.
- `config_non_roce_gid_cache()` depends on provider `query_gid()` results and handles zero GIDs specially; provider inconsistencies can produce sparse or stale cache content.
- Event handling is deferred and allocation in `ib_dispatch_event()` uses `GFP_ATOMIC`; allocation failure silently drops the event.

## Test and Build Signals

- Build signals include correct availability of provider operation fields, netdevice helpers, RCU annotations, and RDMA cache exports.
- Unit-style validation should exercise GID add/delete/lookup with duplicate entries, zero GIDs, default GID slots, netdev-specific matching, and pending-delete references.
- Integration testing should cover RoCE netdevice changes, non-RoCE `query_gid()` cache rebuild, P_Key change events, and security cache enforcement.
- Runtime signals include warnings for GID ref leaks in `release_gid_table()`, query failures for GID/P_Key reads, ratelimited add/delete diagnostics, and link-state logs.
