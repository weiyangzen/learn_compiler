# Research: sources/linux/drivers/block/xen-blkback/xenbus.c

## Purpose
This file is the Xen block backend's XenBus control plane. It discovers frontend state, binds a physical block device into a `xen_vbd`, negotiates ring topology and protocol details, publishes backend capabilities into XenStore, and tears the connection down when the frontend closes or the backend is removed.

## Important APIs/Data Structures
- `struct backend_info`: per-XenBus-device wrapper holding the XenBus node, the live `xen_blkif`, sysfs-facing device numbers, access mode, and a XenBus watch for hotplug-provided `physical-device`.
- `struct xen_blkif`: backend runtime object allocated from `xen_blkif_cachep`; this file initializes its rings, maps grant-backed shared rings, and starts per-ring `xenblkd` threads.
- `struct xen_vbd`: the exported virtual block device description populated by `xen_vbd_create()` from a host `dev_t`.
- XenBus/Xen APIs: `xenbus_watch_pathfmt`, `xenbus_switch_state`, `xenbus_map_ring_valloc`, `bind_interdomain_evtchn_to_irqhandler_lateeoi`, `xenbus_transaction_start/end`.
- Sysfs statistics group: `physical_device`, `mode`, and per-ring aggregated request/sector counters under `statistics/`.

## Control Flow
- `xen_blkbk_probe()` allocates `backend_info`, allocates `xen_blkif`, advertises backend limits such as `feature-max-indirect-segments`, `multi-queue-max-queues`, and `max-ring-page-order`, then enters `XenbusStateInitWait`.
- `backend_changed()` fires when hotplug writes `physical-device`; it reads `mode`, optional `device-type`, derives the frontend handle, opens the backing block device with `xen_vbd_create()`, adds sysfs files, and then tries `xen_update_blkif_status()`.
- `frontend_changed()` reacts to frontend state transitions. On `Initialised` or `Connected`, it disconnects any stale state, calls `connect_ring()` to read ring references and event channels, then calls `xen_update_blkif_status()` to publish capacity/features and launch ring worker threads.
- `connect_ring()` negotiates protocol (`native`, `x86_32`, `x86_64`), persistent grants, queue count, and ring page order, allocates rings, reads per-ring XenStore nodes, allocates pending request objects, and maps each shared ring with `xen_blkif_map()`.
- `connect()` publishes `feature-flush-cache`, discard geometry, barrier support, persistent-grant capability, sector count, readonly/media flags, and sector sizes inside one XenBus transaction before switching to `XenbusStateConnected`.
- Teardown runs through `xen_blkif_disconnect()`, which stops kthreads, waits for inflight I/O to drain, unbinds IRQs, unmaps rings, frees persistent grant caches, frees pending request allocations, and finally releases `xen_vbd` and backend metadata.

## Dependencies
- Linux kernel services: kthreads, page cache invalidation, sysfs, workqueues, slab allocation.
- Xen infrastructure: XenBus state machine, grant-table ring mapping, interdomain event channels.
- Local backend support from `common.h`; this file assumes helpers such as `xen_blkif_schedule`, `xen_blkbk_unmap_purged_grants`, `xen_blkbk_free_caches`, `vbd_sz`, and shared ring/request constants.

## Integration Points
- Integrates upward with XenBus as a backend driver via `xen_blkif_xenbus_init()` and `xen_blkif_xenbus_fini()`.
- Integrates sideways with the hotplug/toolstack path by watching `physical-device` and consuming frontend XenStore keys like `protocol`, `multi-queue-num-queues`, `ring-page-order`, and `feature-persistent`.
- Integrates downward with the host block layer by opening a real block device, probing write-cache/discard capabilities, and exposing those to the guest.

## Risks
- Ring setup is negotiation-heavy; mismatched queue counts, protocol strings, or ring page orders fail connection establishment.
- Disconnect returns `-EBUSY` while inflight I/O remains, so teardown correctness depends on worker shutdown and request accounting staying synchronized.
- Persistent-grant mode improves reuse but adds lifetime complexity around purge lists, cached pages, and delayed freeing.
- `z2ram`-style simple drivers fail locally; here a malformed or malicious frontend can also stress XenStore parsing and grant setup paths.

## Test/Build Signals
- Build signals are the compile-time references to XenBus, grant-table, and backend helpers plus successful creation of `xen_blkif_cachep`.
- Runtime signals are XenBus state transitions, presence of sysfs statistics files, successful publication of capacity/feature nodes, and per-ring `xenblkd` threads starting without `xenbus_dev_fatal()` logs.
