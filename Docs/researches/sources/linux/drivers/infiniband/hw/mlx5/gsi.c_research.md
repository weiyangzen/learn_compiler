# Research: sources/linux/drivers/infiniband/hw/mlx5/gsi.c

## Purpose

`gsi.c` implements the mlx5 special QP1/GSI wrapper used by the RDMA core. It hides the hardware split between a real receive-side GSI QP and optional transmit UD QPs, while presenting one `IB_QPT_GSI` object to upper layers. The file also preserves send completion ordering for GSI work requests and reacts to P_Key changes by lazily creating or refreshing transmit QPs.

## Important APIs and Data Structures

- `struct mlx5_ib_gsi_wr` stores a synthetic completion element, saved `ib_wc`, and a completion flag for the outstanding send ring.
- `struct mlx5_ib_gsi_qp`, declared in `mlx5_ib.h`, owns the internal RX QP, per-index TX QP array, private CQ, outstanding WR ring, producer/consumer indices, port number, and spinlock.
- `mlx5_ib_create_gsi()` allocates the wrapper resources, creates the private CQ, and creates the underlying `MLX5_IB_QPT_HW_GSI` receive QP.
- `mlx5_ib_destroy_gsi()` destroys the RX QP, all created TX QPs, the private CQ, and allocated arrays.
- `mlx5_ib_gsi_modify_qp()`, `mlx5_ib_gsi_query_qp()`, `mlx5_ib_gsi_post_send()`, and `mlx5_ib_gsi_post_recv()` are the QP operation hooks exposed through the broader mlx5 QP implementation.
- `mlx5_ib_gsi_pkey_change()` is called from the port P_Key change work item in `main.c`.

## Control Flow

Creation begins in `mlx5_ib_create_gsi()`. If `set_deth_sqpn` is supported, the wrapper allocates TX slots by P_Key count for IB ports or by LAG port count for active LAG Ethernet ports. It then allocates the outstanding WR ring, creates a private CQ with `handle_single_completion()` as the completion path, and creates the hardware GSI RX QP with `MLX5_IB_QPT_HW_GSI`.

When the visible GSI QP is modified, `mlx5_ib_gsi_modify_qp()` forwards the modification to the RX QP. After the RX QP reaches RTS, `setup_qp()` walks all TX indices, queries the P_Key when relevant, creates missing UD TX QPs with `MLX5_IB_QP_CREATE_SQPN_QP1`, and transitions them INIT to RTR to RTS.

Send posting copies each UD WR into a single-WR local object, chooses a TX QP with `get_tx_qp()`, and records the WR in the outstanding ring before calling `ib_post_send()`. Missing TX QPs are treated as silent drops with a generated success completion. Real completions arrive through `handle_single_completion()`, which updates the stored WC and calls `generate_completions()` so completions are emitted in original posting order.

## Dependencies

This file depends on the mlx5 RDMA private definitions in `mlx5_ib.h`, especially `to_mdev()`, `to_mqp()`, `struct mlx5_ib_qp`, and `struct mlx5_ib_gsi_qp`. It uses RDMA core QP/CQ APIs such as `ib_alloc_cq()`, `ib_create_qp()`, `ib_modify_qp()`, `ib_post_send()`, `ib_post_recv()`, and `ib_destroy_qp()`. Device behavior is gated by mlx5 capabilities such as `set_deth_sqpn`, `port_type`, and driver state such as `dev->lag_active`.

## Integration Points

The QP implementation in other mlx5 files calls these helpers for the `IB_QPT_GSI` path declared in `mlx5_ib.h`. `main.c` stores the active GSI pointer in `dev->devr.ports[port - 1].gsi` and schedules `mlx5_ib_gsi_pkey_change()` from P_Key change events. Completion generation integrates with `mlx5_ib_generate_wc()`, declared in `mlx5_ib.h`.

## Risks

The outstanding WR ring is bounded by `max_send_wr`; posting under a full ring returns `-ENOMEM`. Completion ordering depends on `gsi->lock` consistently covering ring indices, TX QP lookup, and completion state. The `setup_qp()` error path contains `WARN_ON_ONCE(qp)` after a failed RTS transition and does not destroy the newly created QP there, which should be reviewed in context if resource leaks are suspected. LAG TX selection relies on address-handle `xmit_port` and the number of allocated TX slots matching active LAG state.

## Test and Build Signals

Build coverage requires `gsi.c` to compile with the prototypes and structures in `mlx5_ib.h`. Runtime signals include successful creation/destruction of QP1, ability to post sends and receives through the visible GSI QP, ordered send completions from the private CQ, and P_Key change events creating TX QPs for valid P_Key table entries. Negative tests should cover duplicate GSI creation on one port, full outstanding ring handling, missing TX QP silent drops, and failed internal QP creation or modification.
