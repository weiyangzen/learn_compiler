# Research: sources/linux/drivers/infiniband/hw/mlx5/main.c

## Purpose

`main.c` is the central mlx5 RDMA driver module file. It registers auxiliary drivers, creates and removes `mlx5_ib_dev` instances, defines RDMA device operations, runs staged initialization/cleanup profiles, handles port and device events, manages ucontext and mmap behavior, initializes RoCE/LAG/multiport support, and wires feature-specific subsystems such as ODP, DevX, counters, UMR, MACsec, representors, data-direct resources, and delay-drop.

## Important APIs and Data Structures

- `mlx5_ib_init()` and `mlx5_ib_cleanup()` are module entry and exit points.
- `mlx5r_probe()` / `mlx5r_remove()` handle `.rdma` auxiliary devices; `mlx5r_mp_probe()` / `mlx5r_mp_remove()` handle `.multiport` devices.
- `__mlx5_ib_add()` and `__mlx5_ib_remove()` run a `struct mlx5_ib_profile` stage table forward and backward.
- `pf_profile`, `raw_eth_profile`, and `plane_profile` define initialization stages for normal devices, raw Ethernet representors/no-RoCE devices, and SMI plane subdevices.
- `mlx5_ib_dev_ops` is the main `ib_device_ops` table, with supplemental operation tables for SR-IOV, memory windows, XRC, IPoIB enhanced netdevs, port operations, representor ports, and common RoCE WQ/RQT operations.
- `mlx5_ib_alloc_ucontext()`, `mlx5_ib_dealloc_ucontext()`, `mlx5_ib_mmap()`, and UVERBS VAR/UAR handlers implement user context, UAR, VAR, TLP VAR, clock, and mmap-entry behavior.
- `mlx5_ib_query_device()`, `mlx5_ib_query_port()`, `mlx5_ib_query_port_speed()`, `mlx5_ib_add_gid()`, and `mlx5_ib_del_gid()` expose core RDMA device and port behavior.

## Control Flow

Module init allocates an emergency translation page, creates an ordered event workqueue, initializes QP events and ODP, registers representor and data-direct drivers, then registers multiport and RDMA auxiliary drivers. RDMA auxiliary probe allocates `mlx5_ib_dev`, detects link layer and plane count, allocates per-port state, chooses `pf_profile` or `raw_eth_profile`, and calls `__mlx5_ib_add()`.

The stage runner calls each profile stage in order. The INIT stage sets core device fields, initializes per-port RoCE state, queries special mkeys, initializes MACsec GID state, binds multiport masters, discovers SMI and P_Key capabilities, initializes xarrays and locks, creates data-direct resources, and initializes async command context. CAP stage attaches operation tables based on capabilities and initializes node data, local loopback tracking, VAR/TLP VAR regions, user capabilities, and CQ DIM. Later stages initialize flow steering, RoCE, QP/SRQ tables, device resources, ODP, counters, debugfs, BFREGs, DevX, notifiers, IB registration, UMR resources, delay-drop, and restrack.

Port queries dispatch by vport access method: MAD_IFC for physical IB without IB virtualization, HCA vport for IB/HCA access, or NIC vport/RoCE logic for Ethernet. RoCE setup tracks netdevice events, enables RoCE on the NIC vport when appropriate, initializes LAG demux, and dispatches port active/error events based on netdevice carrier transitions.

User context allocation parses ABI versions, optionally creates a DevX UID and privileged UID, calculates or defers BFREG/UAR allocation, allocates a transport domain, initializes doorbell tracking, selects CQE version, and returns a structured response. mmap dispatch handles legacy UAR offsets, dynamic UAR allocation, core clock pages, clock info pages, and modern `rdma_user_mmap_entry` offsets for VAR, TLP VAR, MEMIC, and object UAR mappings.

Event handling queues mlx5 core events onto `mlx5_ib_event_wq`. Port changes become RDMA events, P_Key changes schedule GSI repair work, general delay-drop events schedule debugfs-controlled delay-drop programming, and system errors complete outstanding QPs/CQs before dispatching fatal events and marking the device inactive.

## Dependencies

This file includes many kernel, RDMA core, and mlx5 core headers plus local headers from the listed subset and neighboring mlx5 RDMA modules. Within the requested subset, it depends directly on `mlx5_ib.h`, `ib_rep.h`, `macsec.h`, `mad.c`-declared helpers, `mem.c` declarations, `ib_virt.c` SR-IOV hooks, and `gsi.c` GSI hooks declared in the header. Externally it relies on mlx5 core capability macros, command execution, vport, LAG, eswitch, flow steering, DevX, ODP, UMR, counters, QP/CQ/SRQ, and RDMA uverbs infrastructure.

## Integration Points

`main.c` is the integration point for the entire mlx5 RDMA driver. It exports `raw_eth_profile` for representor creation in `ib_rep.c`; calls MACsec hooks during GID and notifier flows; installs MAD handling from `mad.c`; exposes SR-IOV functions from `ib_virt.c`; relies on GSI helpers for QP1 event repair; and declares add/remove helpers used by representor and SMI subdevice creation. It also registers UAPI definition chains from DevX, flow, QoS, DM, standard types, and CQ creation modules.

## Risks

Stage cleanup ordering is critical because failure cleanup runs already initialized stages in reverse; missing cleanup functions intentionally rely on later or earlier stages and should be audited when adding stages. `__mlx5_ib_add()` returns `-ENOMEM` for any stage failure instead of preserving the original error, which can obscure diagnostics. Multiport binding uses global lists, per-port spinlocks, refcounts, and completions; races around unaffiliation are high risk. mmap offset decoding supports both legacy and object-backed mappings, so index/command encoding must remain ABI-compatible. Capability-driven operation-table installation means tests must cover multiple device types: IB, RoCE, representor, raw Ethernet, PF, VF, multiport, LAG, and SMI plane subdevices.

## Test and Build Signals

Build signals include successful module compilation with the staged profile symbols, UVERBS definitions, and conditional feature stubs. Runtime signals include auxiliary probe/remove success, IB device registration/unregistration, correct `ibv_query_device` and `ibv_query_port` output, ucontext allocation and mmap behavior for UAR/VAR/clock pages, RoCE GID add/delete, netdevice-driven port events, LAG and multiport affiliation, representor load/unload, delay-drop debugfs creation when supported, and clean teardown after partial stage failure. Module load/unload should leave no non-empty xarrays, allocated MEMIC pages, or active data-direct/MACsec state warnings.
