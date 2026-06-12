# Research: sources/linux/drivers/infiniband/hw/mlx5/counters.c

## Purpose
`counters.c` implements mlx5 RDMA hardware statistics, RDMA counter objects, flow counters, optional operation flow counters, per-QP counter binding, and switchdev/vport counter handling. It registers the relevant RDMA core device operations and allocates firmware Q-counter sets.

## Important APIs/Data Structures
- Lifecycle APIs are `mlx5_ib_counters_init()` and `mlx5_ib_counters_cleanup()`.
- Flow-counter APIs are `mlx5_ib_flow_counters_set_data()` and `mlx5_ib_counters_clear_description()`.
- `mlx5_ib_get_counters_id()` returns the firmware counter set ID for a device/port.
- `mlx5r_is_opfc_shared_and_in_use()` handles packet/byte operation counter sharing.
- `struct mlx5_ib_counter` describes a statistic name, firmware output offset, or operation-counter type.
- `struct mlx5_rdma_counter` extends `struct rdma_counter` with operation flow counters and a QPN xarray.
- Static descriptor arrays define basic Q counters, vport Q counters, retransmission/out-of-sequence/enhanced error/RoCE acceleration counters, congestion counters, extended PPCNT counters, and optional flow-table operation counters.
- `hw_stats_ops`, `hw_switchdev_stats_ops`, `hw_switchdev_vport_op`, and `counters_ops` register RDMA core callbacks.

## Control Flow
Initialization always installs generic `ib_counters` create/destroy/read operations. If firmware supports QP counters, it installs the appropriate hardware stats ops for normal or switchdev mode and allocates per-port counter metadata plus firmware Q-counter IDs. Counter allocation counts capability-dependent descriptors, allocates descriptor/offset arrays, fills names and offsets, and issues `ALLOC_Q_COUNTER` commands.

Stats reads choose the correct counter set for the requested port, query Q counters directly or through an eswitch vport path, optionally query extended PPCNT and congestion counters, then query enabled optional operation flow counters. RDMA counter binding lazily allocates a Q-counter set, attaches it to a QP, and optionally binds per-QP operation flow counters. Unbind reverses flow-counter bindings and detaches the QP. Deallocation destroys flow counters and deallocates Q-counter sets.

Flow counters are created for `ib_counters` objects on demand. Userspace can provide description/index pairs, which are copied from userspace, validated against packet/byte counter IDs, stored under a mutex, and later used by `mlx5_ib_read_counters()` to map raw packet/byte readings into the caller's output buffer. Optional hardware stats can be enabled or disabled through `mlx5_ib_modify_stat()`, which creates/destroys flow counters and flow steering rules while sharing packet and byte counters where possible.

## Dependencies
The file depends on mlx5 RDMA private structures, mlx5 eswitch/vport helpers, flow-counter and flow-steering helpers, QP counter attachment helpers, RDMA core stats/counter APIs, mlx5 command layouts, capability macros, PPCNT register access, xarray, mutexes, and userspace copy helpers.

## Integration Points
RDMA core calls the registered stats and counter callbacks. QP code integrates through `mlx5_ib_qp_set_counter()` and per-QP bind/unbind paths. Flow steering code integrates through `mlx5_ib_fs_add_op_fc()`, `mlx5_ib_fs_remove_op_fc()`, `mlx5r_fs_bind_op_fc()`, and `mlx5r_fs_unbind_op_fc()`. Switchdev representor code provides vport metadata for aggregated vport Q-counter queries. Flow creation paths call `mlx5_ib_flow_counters_set_data()` to associate userspace counter descriptions with flow-counter handles.

## Risks
Counter descriptor counts, offsets, and `stats->value[]` indices must remain exactly aligned across allocation, fill, read, and optional operation-counter paths. Switchdev uses port index indirection and a helper counter port, so off-by-one port handling can return the wrong counter set. Optional operation counters share packet/byte flow counters; teardown must avoid destroying a shared `mlx5_fc` twice. Flow counter descriptions are copied from userspace and are accepted only before first binding; misuse returns `-EINVAL`. Per-QP bind failure paths must detach counters and destroy newly allocated Q-counter IDs to avoid leaking firmware resources.

## Test/Build Signals
Build signals include successful compilation with RDMA stats, mlx5 eswitch, flow steering, and command APIs. Runtime tests should cover device and port stats allocation, `get_hw_stats()` full and indexed reads, switchdev representor vport stats, capability-dependent descriptor presence, enabling/disabling optional stats, per-QP counter bind/update/unbind/dealloc, flow counter creation/read/destroy through uverbs, shared packet/byte operation counters, cleanup after partial allocation failure, and operation when `max_qp_cnt` is absent.
