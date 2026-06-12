# Research: sources/linux/drivers/infiniband/hw/mlx4/main.c

## Purpose
`main.c` is the mlx4 InfiniBand/RoCE driver entry point and RDMA-core provider glue. It probes auxiliary mlx4 IB devices, allocates global device resources, publishes `ib_device_ops`, manages RoCE GID tables and netdev state, exposes device stats/sysfs attributes, implements flow steering and multicast attach/detach, handles mlx4 core events, and coordinates driver module init/cleanup.

## Important APIs/Data Structures
- `mlx4_ib_probe()` and `mlx4_ib_remove()` allocate and tear down `struct mlx4_ib_dev`, private PD/UAR resources, EQ assignments, counters, RDMA registration, MAD/SR-IOV services, netdevice notifiers, and mlx4 event notifiers.
- `mlx4_ib_dev_ops` is the base RDMA verbs operation table. It binds PD, CQ, QP, SRQ, AH, MR, MAD, query, mmap, multicast, and port operations to mlx4 implementations.
- Optional operation tables add RSS WQ/indirection table operations, memory-window operations, XRC operations, flow steering operations, and hardware stats operations according to device capabilities.
- RoCE GID management is handled by `mlx4_ib_add_gid()`, `mlx4_ib_del_gid()`, `mlx4_ib_update_gids()`, and `mlx4_ib_gid_index_to_real_index()`, using `struct gid_entry` and `struct gid_cache_context` from `mlx4_ib.h`.
- Query and modify paths include `mlx4_ib_query_device()`, `__mlx4_ib_query_port()`, `__mlx4_ib_query_gid()`, `__mlx4_ib_query_pkey()`, `mlx4_ib_modify_device()`, and `mlx4_ib_modify_port()`.
- Flow steering is implemented through `parse_flow_attr()`, `__mlx4_ib_create_flow()`, `mlx4_ib_create_flow()`, `mlx4_ib_destroy_flow()`, and steering-QP helpers.
- Event handling is centralized in `mlx4_ib_event()`, with helpers for catastrophic errors, bonded port state, SL-to-VL refresh, and slave init/shutdown.

## Control Flow
Module initialization creates the ordered `mlx4_ib` workqueue, initializes QP event and CM subsystems, initializes multicast-group support, and registers the mlx4 auxiliary driver. Probe first counts IB-transport ports and exits if none exist. It then allocates the RDMA device, private PD and UAR, maps the UAR, installs operation tables based on capabilities, assigns EQs, initializes node data and SL-to-VL cache through MAD queries, sets up per-port counter lists, reserves steering QPN ranges when DMFS/IPoIB support is available, initializes RoCE MAC defaults, allocates diagnostic counters, registers with RDMA core, initializes MAD and SR-IOV services, registers netdev/RoCE-v2 configuration, marks the device active, publishes devlink IB port type, initializes P_Key virtualization, starts active slave tunnel contexts, and registers the mlx4 core event notifier.

Remove reverses the probe sequence: unregister event notification, clear devlink port types, mark inactive, flush the workqueue, unregister netdev notifier, close SR-IOV, clean MAD agents, unregister the RDMA device, free diagnostics, release steering QPN ranges, unmap UAR, free counters, close IB ports, release EQs, free UAR/PD, and deallocate the `ib_device`.

RoCE GID changes are serialized with `iboe.lock`. Add checks for an identical GID/type/VLAN entry, increments refcounts when found, otherwise allocates a free hardware slot and pushes the full GID table to firmware. Delete decrements the cached context and clears hardware state when the last reference leaves. Netdev notifiers update `iboe.netdevs`, dispatch port-state events, and update QP1 proxy source MAC state for multifunction devices.

Core mlx4 events enter `mlx4_ib_event()`. Port-up/down events map to RDMA port events, catastrophic errors mark the device inactive and notify CQs with outstanding work, port-management changes are queued or handled directly by `mad.c`, and slave init/shutdown queues tunnel setup/teardown plus alias-GUID notifications.

## Dependencies
This file depends on Linux module/init, netdevice, VLAN, IPv6, bonding, RTNL, devlink, workqueue, bitmap, and sysfs/stat APIs; RDMA core verbs, uverbs, cache, address, and MAD APIs; and mlx4 core command, device, QP, counter, EQ, flow-steering, port, and event interfaces. It relies on `mlx4_ib.h` for all provider-private object layouts and cross-file prototypes.

## Integration Points
`main.c` is the hub for the mlx4_ib provider. `mr.c` supplies MR/MW verbs installed in `mlx4_ib_dev_ops` and optional MW ops. `mad.c` supplies MAD processing, MAD agent setup, SR-IOV tunnel lifecycle, P_Key/GUID event helpers, and SL-to-VL update entry points. `mcg.c` supplies multicast SA aggregation used by SR-IOV tunnel handlers and is initialized at module load. Other mlx4_ib source files supply AH, CQ, QP, SRQ, doorbell, CM, alias GUID, and sysfs implementations referenced through the shared header. The mlx4 core auxiliary framework invokes probe/remove through `mlx4_ib_adrv`.

## Risks
Probe has a long resource ladder with many capability-dependent branches; an unwind mismatch can leak EQs, counters, diagnostic arrays, UAR mappings, or steering QPN ranges. RoCE GID updates allocate a copy under lock and push firmware state after unlock, so rollback paths must keep the software cache consistent with hardware failures. Bonded mode rewrites visible port counts and mirrors steering/multicast rules, increasing risk of wrong port numbers. Flow creation mutates `flow_attr->port` temporarily for bonded mirrors and must restore it. Catastrophic-error CQ notification walks shared QP/CQ lists under nested locks and relies on reset-flow synchronization. Netdev callbacks assume init_net and device-parent matching; stale netdev pointers are guarded by notifier updates but remain sensitive to locking.

## Test/Build Signals
Build signals include successful linkage of every function referenced by `ib_device_ops`, optional ops, mlx4 auxiliary registration, and module init/exit. Runtime signals include probe success on IB-only, RoCE-only, mixed, bonded, multifunction master, and slave configurations; correct RDMA device attributes and immutable port data; user-context mmap of UAR/BF/clock pages; GID add/delete table updates including RoCE v1/v2; flow steering attach/detach and multicast attach/detach; hardware stats allocation/query; netdev up/down/changeaddr event propagation; active-slave SR-IOV tunnel setup; catastrophic-error notification to CQs; and clean remove/error-path execution.
