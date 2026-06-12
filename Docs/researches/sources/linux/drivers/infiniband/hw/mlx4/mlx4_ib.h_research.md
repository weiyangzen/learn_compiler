# Research: sources/linux/drivers/infiniband/hw/mlx4/mlx4_ib.h

## Purpose
`mlx4_ib.h` is the private provider contract for the mlx4 InfiniBand/RoCE driver. It defines driver-wide constants, object wrappers around RDMA core objects, SR-IOV tunnel and alias-GUID state, RoCE GID/cache state, P_Key/counter/sysfs state, the main `mlx4_ib_dev` object, conversion helpers, and cross-file function prototypes.

## Important APIs/Data Structures
- Object wrappers include `struct mlx4_ib_ucontext`, `mlx4_ib_pd`, `mlx4_ib_xrcd`, `mlx4_ib_cq`, `mlx4_ib_mr`, `mlx4_ib_mw`, `mlx4_ib_qp`, `mlx4_ib_srq`, `mlx4_ib_ah`, and `mlx4_ib_rwq_ind_table`.
- Queue and packet constants include SQ headroom limits, UD/LSO header sizing, tunnel/wire buffer counts, and page-size support for MTT registration.
- `enum mlx4_ib_qp_flags` and `enum mlx4_ib_qp_type` add mlx4-specific QP creation flags and proxy/tunnel SQP types on top of RDMA core QP types.
- SR-IOV tunnel types include `struct mlx4_ib_tunnel_header`, `mlx4_rcv_tunnel_hdr`, `mlx4_ib_demux_pv_qp`, `mlx4_ib_demux_pv_ctx`, `mlx4_ib_demux_ctx`, and `mlx4_ib_sriov`.
- Alias GUID state is modeled by `struct mlx4_sriov_alias_guid_info_rec_det`, `mlx4_sriov_alias_guid_port_rec_det`, and `mlx4_sriov_alias_guid`.
- RoCE and GID state uses `struct gid_cache_context`, `gid_entry`, `mlx4_port_gid_table`, and `mlx4_ib_iboe`.
- `struct mlx4_ib_dev` aggregates the RDMA device, mlx4 core device, private UAR/PD, MAD agents, SR-IOV state, RoCE state, counters, EQ table, sysfs state, steering state, QP lists, and event notifier.
- Inline `to_m*()` helpers convert RDMA core objects back to mlx4-private wrappers.

## Control Flow
The header has no executable control flow beyond inline helpers, but it defines the structure that other mlx4_ib files follow. RDMA core allocates objects with sizes registered in `main.c`; code then converts them through `to_mdev()`, `to_mpd()`, `to_mmr()`, `to_mqp()`, and related helpers to reach mlx4-private state. MR code uses `mlx4_ib_mr` fields for MTTs, umem, and fast-reg page maps. MAD and multicast code use demux/tunnel structures for per-port workqueues, QP arrays, DMA rings, GUID caches, and multicast RB trees. Main probe initializes the top-level `mlx4_ib_dev` fields and installs function pointers declared here into RDMA core operation tables.

## Dependencies
The header depends on Linux list, mutex, IDR, notifier, compiler, and mlx4 low-level device/doorbell/QP/CQ headers, plus RDMA verbs, umem, MAD, and SA headers. It intentionally exposes prototypes for functions implemented across mlx4_ib source files, so changes here affect all driver compilation units.

## Integration Points
Every listed source file includes this header. `main.c` owns `struct mlx4_ib_dev` allocation, operation table installation, event delivery, and many prototypes declared here. `mad.c` consumes tunnel, MAD, SR-IOV, P_Key, alias GUID, and event prototypes. `mcg.c` uses demux context fields, multicast workqueue state, send helpers, and sysfs multicast hooks. `mr.c` implements the MR/MW prototypes and uses `mlx4_ib_mr`, `mlx4_ib_mw`, `to_mdev()`, `to_mpd()`, and `to_mmr()`. Other mlx4_ib modules rely on the same object wrappers and prototypes for AH, CQ, QP, SRQ, CM, sysfs, and alias GUID behavior.

## Risks
Because this is a shared private ABI, field layout and semantic changes have broad blast radius. The wrapper objects embed RDMA core objects, so `container_of()` helpers require exact member names and allocation sizes to match `INIT_RDMA_OBJ_SIZE()` registrations. SR-IOV state includes nested workqueues, pointers, atomics, locks, RB trees, and xarrays; inconsistent initialization or teardown in users of these fields can break lifetime safety. Constants such as tunnel buffer counts, `MAX_REGS_PER_FLOW`, alias GUID limits, and `MLX4_PAGE_SIZE_SUPPORTED` constrain assumptions in multiple files. Locking comments, especially around `going_down_lock` and counter/P_Key lists, must be honored by callers in interrupt and process context.

## Test/Build Signals
Build signals are broad: all mlx4_ib compilation units must agree with the prototypes, inline helpers, object sizes, enum values, and included kernel/RDMA APIs. Runtime signals include correct object allocation/conversion for every verbs object type, successful MR/MW/QP/CQ/AH/SRQ operations, stable SR-IOV tunnel setup and teardown, correct RoCE GID cache behavior, functioning multicast sysfs state, P_Key virtualization, flow steering registrations, hardware stats, and event notifier paths. Any header regression is likely to surface as compile failures, RDMA object-size mismatches, null/private pointer faults, or broken probe.
