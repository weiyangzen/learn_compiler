# Research: sources/linux/drivers/infiniband/hw/mlx5/wr.h

## Purpose
This header exposes shared mlx5 work-request posting helpers and inline SQ-fragment utilities used by send/receive and UMR posting code.

## Important APIs/Data Structures
- `MLX5_IB_SQ_UMR_INLINE_THRESHOLD` defines when UMR translation data is embedded inline in the SQ.
- `struct mlx5_wqe_eth_pad` reserves a 16-byte Ethernet padding segment.
- `get_sq_edge()` finds the end of the current contiguous SQ fragment.
- `handle_post_send_edge()` advances WQE construction to the next fragment when the segment pointer reaches an edge.
- `mlx5r_memcpy_send_wqe()` copies variable-length data into a send WQE across fragment boundaries.
- Function declarations expose WQE begin/finish/ring operations and post-send/post-recv entry points, including drain/nodrain wrappers.

## Control Flow
The inline helpers are called repeatedly during WQE construction. Copy operations write until the current edge, advance to the next SQ fragment when necessary, keep the WQE size in 16-byte units, and leave the segment pointer aligned for the next segment.

## Dependencies
- Includes `mlx5_ib.h` for QP, WQ, and fragment-buffer types.
- Uses mlx5 fragment-buffer helpers and constants such as `MLX5_SEND_WQE_BB`.
- Exposes verbs-facing `ib_qp`, `ib_send_wr`, and `ib_recv_wr` signatures.

## Integration Points
- Included by `wr.c` and any mlx5 code that needs to construct send WQEs across fragmented SQ memory.
- The drain wrappers adapt the common post functions to normal and drain-mode provider callbacks.
- UMR registration code relies on the inline copy helper for small translation lists.

## Risks
- Edge math uses WQE stride indexes and assumes power-of-two queue sizes; off-by-one errors can overwrite adjacent WQEs.
- Pointer arithmetic across fragments must preserve 16-byte alignment expected by hardware.
- The drain wrappers are simple pass-throughs, so all drain semantics must be implemented in the shared C functions.

## Test/Build Signals
- Build signals are direct: users fail to compile if mlx5 WQ/QP fields or fragment APIs drift.
- Runtime signals are clean send posting across SQ wraparound and fragmented buffers, especially with inline data and UMR inline descriptors.
