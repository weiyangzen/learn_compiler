# Research: sources/linux/drivers/infiniband/hw/mlx5/qp.c

## Purpose
`qp.c` is the mlx5 InfiniBand verbs implementation for queue pairs and receive work queues. It handles QP creation, destruction, modification, query, event delivery, drain helpers, raw Ethernet QP/RSS/TIR/TIS handling, DCI/DCT/XRC special cases, WQE reading helpers, BFREG allocation, and receive WQ / RWQ indirection table operations.

## Important APIs/Data Structures
- Public verbs-style entry points include `mlx5_ib_create_qp`, `mlx5_ib_destroy_qp`, `mlx5_ib_modify_qp`, `mlx5_ib_query_qp`, `mlx5_ib_create_wq`, `mlx5_ib_destroy_wq`, `mlx5_ib_modify_wq`, `mlx5_ib_create_rwq_ind_table`, `mlx5_ib_destroy_rwq_ind_table`, `mlx5_ib_alloc_xrcd`, `mlx5_ib_dealloc_xrcd`, `mlx5_ib_drain_sq`, `mlx5_ib_drain_rq`, `mlx5_ib_qp_set_counter`, `mlx5_ib_qp_event_init`, and `mlx5_ib_qp_event_cleanup`.
- Core internal structures include `struct mlx5_ib_qp`, `struct mlx5_ib_qp_base`, `struct mlx5_ib_wq`, `struct mlx5_ib_raw_packet_qp`, `struct mlx5_ib_sq`, `struct mlx5_ib_rq`, `struct mlx5_ib_rwq`, and `struct mlx5_create_qp_params`.
- Firmware command wrappers from `qp.h`/`qpc.c` are used through `mlx5_qpc_create_qp`, `mlx5_core_qp_modify`, `mlx5_core_destroy_qp`, `mlx5_core_create_rq_tracked`, `mlx5_core_destroy_rq_tracked`, `mlx5_core_create_sq_tracked`, `mlx5_core_destroy_sq_tracked`, `mlx5_core_create_dct`, and `mlx5_core_destroy_dct`.
- State, type, and capability translation helpers include `to_mlx5_state`, `to_mlx5_st`, `to_ib_qp_state`, `mlx5r_ib_rate`, `set_qpc_atomic_flags`, `ib_mask_to_mlx5_opt`, `get_atomic_mode`, and the `opt_mask` transition table.

## Control Flow
- QP creation starts in `mlx5_ib_create_qp`: initialize device SRQ resources, validate QP type and caller flow, parse user command data, process vendor and standard create flags, validate attributes, dispatch to `create_qp`, then copy any response to userspace. `create_qp` selects DCT, DCI, XRC target, GSI, RSS raw, user QP, or kernel QP creation paths.
- User QP creation maps user queues and doorbells in `_create_user_qp`, fills QPC fields in `create_user_qp`/`create_dci`, and creates either a normal QP or raw packet SQ/RQ/TIR/TIS objects. Kernel QP creation allocates fragment buffers, doorbells, WR tracking arrays, fills PAS entries, and creates a firmware QP.
- Modification starts in `mlx5_ib_modify_qp`, validates mask/state transitions, handles DCT and GSI special paths, then calls `__mlx5_ib_modify_qp`. That function builds a QPC, fills path, MTU, PKEY, counters, atomic, retry, PSN, CQ, port, and LAG-affinity fields, chooses the firmware opcode from the transition table, and dispatches either `mlx5_core_qp_modify` or raw packet RQ/SQ modification.
- Query dispatches GSI, DCT, raw packet, and normal QP paths. Normal queries use `mlx5_core_qp_query` and decode QPC state/path/capability fields; raw packet queries combine RQ and SQ state into a synthetic IB QP state.
- Destruction resets active QPs, removes the QP from device and CQ reset-flow lists, cleans kernel CQEs when applicable, destroys firmware resources, and frees user/kernel memory mappings. RSS raw QPs only destroy their TIR.

## Dependencies
- Uses RDMA core objects and helpers: `struct ib_qp`, `struct ib_pd`, `struct ib_udata`, `ib_copy_from_udata`, `ib_copy_to_udata`, `ib_modify_qp_is_ok`, `rdma_ah_attr`, CQ and WQ APIs, and restrack metadata.
- Uses mlx5 firmware command layouts and helpers: `MLX5_SET`, `MLX5_GET`, `MLX5_CAP_*`, QPC/RQC/SQC/TIR/TIS/RQT command structures, page-array population, and debug/counter/rate-limit helpers.
- Depends on local mlx5 IB modules for CQs, GSI, memory mapping, flow steering, LAG, DevX/ucontext data, device resources, and raw Ethernet profile behavior.

## Integration Points
- `qpc.c` owns low-level QP/RQ/SQ/DCT command tracking and event lookup used by this file.
- `srq.c`/`srq_cmd.c` provide SRQ numbers and default SRQ resources referenced when QPs use SRQs, XRC, DCI, DCT, or no receive queue.
- `umr.c` relies on `MLX5_IB_QPT_REG_UMR` kernel QPs created here and on QP modify transitions to bring UMR QPs to RTS.
- RDMA core invokes these callbacks through mlx5 IB device ops registered elsewhere; netlink/resource tracking observes QP subtype data through `restrack.c`.

## Risks
- The file combines many QP types and capability gates; small changes can break one path while passing another, especially raw packet/RSS/DCI/DCT/XRC edge cases.
- User command parsing depends on exact struct sizes, cleared reserved fields, and old/new rdma-core compatibility.
- Resource teardown is order-sensitive: CQ list removal, reset transitions, tracked core resource refs, BFREG release, doorbell unmap, umem release, and flow rule/rate-limit cleanup must stay balanced.
- Raw packet QPs are split into SQ/RQ/TIS/TIR objects, so state mapping and partial-create unwind paths carry higher leak and stale-state risk.
- LAG affinity, counter assignment, OOO DP, packet pacing, timestamp format, and CQE scatter behavior are all capability-dependent and easy to regress without hardware coverage.

## Test/Build Signals
- Compile signals include valid mlx5 command layout field names, no sparse/lockdep annotation regressions in CQ locking helpers, and no undefined feature macros across kernel configs.
- Runtime signals include successful create/modify/query/destroy for RC/UC/UD/raw packet/XRC/DCI/DCT/GSI/UMR QPs, correct userspace response sizes, QP events delivered through `mlx5_ib_qp_event_wq`, and clean unload with no resource leaks.
- Hardware or integration tests should exercise raw Ethernet RSS and non-RSS flows, DCT INIT-to-RTR creation, LAG affinity, counter binding before and after RTS, WQ creation/modification, RWQ indirection tables, and drain helpers under normal and internal-error states.
