# Research: sources/linux/drivers/infiniband/hw/mlx5/srq.c

## Purpose
`srq.c` implements the RDMA verbs-facing shared receive queue logic for mlx5 IB. It creates, modifies, queries, destroys, posts receive WRs to, and handles events for basic, XRC, and tag-matching SRQs.

## Important APIs/Data Structures
- Public entry points: `mlx5_ib_create_srq`, `mlx5_ib_modify_srq`, `mlx5_ib_query_srq`, `mlx5_ib_destroy_srq`, `mlx5_ib_free_srq_wqe`, and `mlx5_ib_post_srq_recv`.
- User/kernel creation helpers: `create_srq_user`, `create_srq_kernel`, `destroy_srq_user`, and `destroy_srq_kernel`.
- Uses `struct mlx5_ib_srq` for IB-visible SRQ state, `struct mlx5_core_srq` for firmware/common resource state, and `struct mlx5_srq_attr` to pass firmware parameters to `srq_cmd.c`.
- `mlx5_ib_srq_event` maps mlx5 SRQ events to IB events.

## Control Flow
- Creation validates SRQ type and requested WR/SGE limits against device capabilities, initializes locks, computes power-of-two WQE count, descriptor size, WQE shift, and buffer size, then prepares either user memory/doorbell mappings or kernel buffers/free-list state.
- It fills `mlx5_srq_attr` with queue sizing, flags, XRC default/resource number, tag-matching parameters, CQ number, PD, and doorbell DMA, then calls `mlx5_cmd_create_srq`. On success it stores the event callback, exposes the SRQ number for XRC, and copies the response to userspace if needed.
- Modify only supports low-watermark arming; resizing through `IB_SRQ_MAX_WR` returns `-EINVAL`.
- Query allocates an output attr, calls `mlx5_cmd_query_srq`, and returns low watermark plus cached max WR/SGE values.
- Destroy calls `mlx5_cmd_destroy_srq` first, then releases user mappings or kernel buffers.
- Posting receive WRs takes the SRQ spinlock, validates device state and SGE count, consumes free-list WQE indexes, writes scatter entries and optional terminate scatter-list marker, updates the WQE counter, uses a write memory barrier, and updates the doorbell record.

## Dependencies
- Uses RDMA core udata/umem APIs, mlx5 doorbell and fragment buffer helpers, WQE data segment formats, and local `srq.h` command declarations.
- Depends on device resources such as default CQs/SRQs/XRCDs and terminate scatter-list mkey.
- Firmware object creation/query/arm/destroy is delegated to `srq_cmd.c`.

## Integration Points
- QP creation in `qp.c` references SRQ numbers for QPs using SRQs, XRC, DCI/DCT defaults, and tag-matching offload.
- SRQ command tracking and async events are handled by `srq_cmd.c`, which calls `mlx5_ib_srq_event`.
- Completion processing paths can return WQEs to the SRQ free list through `mlx5_ib_free_srq_wqe`.

## Risks
- SRQ buffer sizing uses power-of-two arithmetic and descriptor alignment; overflow or underflow checks must remain intact.
- User input compatibility depends on validating reserved fields and optional user index handling for non-basic SRQs.
- Posting receives directly manipulates WQE free-list links under a spinlock; missed barriers or incorrect termination segments can cause hardware to read incomplete descriptors.
- Tag-matching list sizing is capability-sensitive and must reject unsupported `max_num_tags`.
- Destroy order assumes firmware SRQ destruction succeeds before user/kernel backing memory is released.

## Test/Build Signals
- Build signals include valid `mlx5_ib_create_srq` udata structs, WQE struct offsets, and `mlx5_cmd_*_srq` declarations.
- Runtime tests should create/query/arm/destroy user and kernel basic SRQs, XRC SRQs, and tag-matching SRQs; post receives up to full/empty boundaries; and verify SRQ limit/error event delivery.
