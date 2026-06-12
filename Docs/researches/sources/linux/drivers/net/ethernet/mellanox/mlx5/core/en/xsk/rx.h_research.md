# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/rx.h

## Purpose

This header declares the AF_XDP RX allocation and CQE conversion entry points used by mlx5e RX queue handlers. It separates XSK-specific RX behavior from the generic RX path while keeping the call surface small.

## Important APIs/Data Structures

- `mlx5e_xsk_alloc_rx_mpwqe` fills a striding RQ MPWQE with XSK-backed frames.
- `mlx5e_xsk_alloc_rx_wqes_batched` and `mlx5e_xsk_alloc_rx_wqes` fill cyclic RX WQEs from the XSK pool.
- `mlx5e_xsk_skb_from_cqe_mpwrq_linear` and `mlx5e_xsk_skb_from_cqe_linear` turn received XSK-backed CQEs into either consumed XDP actions or copied SKBs.

## Control Flow

Generic RX refill code selects one of the allocation functions based on RQ type and batching support. CQE handlers call the matching SKB conversion function for MPWRQ or cyclic queues; those functions may return `NULL` when XDP consumed or dropped the packet.

## Dependencies

The header depends on `en.h` for `struct mlx5e_rq`, `struct mlx5e_mpw_info`, `struct mlx5e_wqe_frag_info`, and mlx5 CQE types. It also exposes `struct sk_buff` return values to the normal networking receive stack.

## Integration Points

It is used by mlx5e RX datapath files that decide whether a channel is backed by a regular page pool or AF_XDP UMEM. It bridges the XSK RX implementation with XDP execution and normal SKB delivery.

## Risks

The prototypes encode assumptions about linear SKB mode and one-fragment cyclic XSK WQEs. Any caller using them for non-linear or multi-fragment configurations would violate implementation assumptions in `rx.c`.

## Test/Build Signals

Successful compile confirms the RX path can reference these functions. Runtime coverage should show XSK-backed queues refilling, receiving, and returning SKBs or `NULL` consistently for XDP actions.
