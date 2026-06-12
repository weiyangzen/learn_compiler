# Research: sources/linux/drivers/infiniband/hw/mlx4/qp.c

## Purpose
`qp.c` implements Mellanox mlx4 RDMA queue pair and receive work queue support. It is the provider-side implementation for QP creation, destruction, state transitions, work request posting, query, RSS indirection, special QP tunneling/proxy behavior, and queue draining.

## Important APIs/Data Structures
- Public verbs entry points include `mlx4_ib_create_qp()`, `mlx4_ib_destroy_qp()`, `mlx4_ib_modify_qp()`, `mlx4_ib_query_qp()`, `mlx4_ib_post_send()`, and `mlx4_ib_post_recv()`.
- WQ/RSS entry points include `mlx4_ib_create_wq()`, `mlx4_ib_modify_wq()`, `mlx4_ib_destroy_wq()`, and `mlx4_ib_create_rwq_ind_table()`.
- Drain and event lifecycle helpers include `mlx4_ib_drain_sq()`, `mlx4_ib_drain_rq()`, `mlx4_ib_qp_event_init()`, and `mlx4_ib_qp_event_cleanup()`.
- `struct mlx4_ib_qp`, `struct mlx4_ib_sqp`, `struct mlx4_ib_wq`, `struct mlx4_qp_context`, CQ lists, GID lists, steering rules, proxy buffers, and WRID arrays carry most per-QP state.
- `mlx4_ib_opcode[]` maps RDMA core `IB_WR_*` opcodes to mlx4 hardware opcodes for send WQE construction.

## Control Flow
QP creation validates the requested type and flags, computes receive/send queue layout, pins user memory or allocates kernel buffers, creates MTTs, maps doorbells, reserves a QPN, allocates the hardware QP, precomputes the doorbell QPN, and links the QP into device and CQ reset-flow lists. Special QPs may be converted into proxy or tunnel variants when SR-IOV/multifunction mode is active.

Modification flows through `__mlx4_ib_modify_qp()`, which validates legal state transitions, fills a `mlx4_qp_context`, sets port/path/PKey/MTU/PSN/access parameters, handles RoCE MAC/VLAN/GID tracking, brings RSS WQs up or down, and calls `mlx4_qp_modify()`. `mlx4_ib_modify_wq()` wraps this path for receive WQs by translating WQ states to QP hardware states.

Posting send WRs locks the SQ, checks overflow and state, builds opcode-specific segments, writes data segments in reverse order, issues memory barriers, sets ownership/opcode, rings the send doorbell, and stamps spare WQEs to protect against prefetch. Posting receive WRs writes receive data segments, records WRIDs, advances the RQ head, and updates the doorbell record. Query reads hardware context and converts mlx4 state/path fields back into RDMA core attributes. Destruction resets non-reset QPs, unregisters MAC/VLAN resources, removes reset-flow/CQ list entries under locks, cleans CQs for kernel QPs, frees hardware resources, memory, doorbells, proxy buffers, and SQP metadata.

## Dependencies
The file depends on RDMA core QP/CQ/WQ/uverbs APIs, mlx4 core QP/SRQ/resource/steering commands, DMA and MTT helpers, RoCE address/GID helpers, IB MAD packing helpers, netdevice/ethernet/IP headers, and provider-private structures from `mlx4_ib.h` plus mlx4 userspace ABI definitions.

## Integration Points
RDMA core calls these functions through mlx4 provider operation tables declared outside this file. CQ code depends on the QP-to-CQ lists maintained here for reset cleanup and CQ cleaning. SRQ code is consulted when cleaning receive CQEs. Addressing paths integrate with GID cache, RoCE UDP/GID type handling, MAC/VLAN registration, multicast steering, and SR-IOV proxy/tunnel QPs. RSS WQs and indirection tables integrate with raw-packet receive steering. Device reset paths rely on the global `dev->qp_list` and CQ send/recv lists updated during create/destroy.

## Risks
Queue layout and WQE size calculations are sensitive to power-of-two rounding, inline receive sizing, SQ spare WQEs, and hardware stride limits. The send path relies on strict `wmb()` ordering before ownership and doorbell writes; relaxing it can expose partially written WQEs to hardware. Special QP, proxy, tunnel, and RoCEv2 header construction mixes IB and Ethernet addressing and is prone to port, VLAN, MAC, and QKey regressions. Error paths span user memory, MTTs, doorbells, QPN ranges, proxy buffers, and CQ lists; leaks or double frees are likely if cleanup ordering changes. Lock ordering between send and receive CQs is explicitly handled to avoid deadlocks.

## Test/Build Signals
Build signals are compilation of mlx4 RDMA support with QP, CQ, SRQ, and uverbs symbols available. Runtime signals include successful kernel and userspace QP create/modify/query/destroy for RC, UC, UD, raw packet, XRC, SMI/GSI, RSS, and WQ objects; send/recv posting with overflow and invalid-SGE failures; RoCE path setup with VLAN/MAC/GID behavior; SR-IOV special QP tunnel/proxy traffic; CQ cleanup during destroy; and `ib_drain_qp()` behavior during normal operation and internal-error reset flow.
