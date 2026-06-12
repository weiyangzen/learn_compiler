# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/xdp.h

## Purpose

This header defines the mlx5e XDP transmit-side interface shared by normal RQs, AF_XDP/XSK queues, and external XDP redirect users. It describes how XDP packets are represented for completion cleanup, declares the driver XDP entry points, and provides hot-path helpers for XDP doorbells, MPWQE inline decisions, data-segment construction, and the XDP completion FIFO.

## Important APIs/Data Structures

- `enum mlx5e_xdp_xmit_mode` distinguishes completion ownership for `xdp_frame`, driver-owned page, and XSK UMEM transmissions.
- `union mlx5e_xdp_info` is the compact FIFO payload used by XDP SQ completion handling; it can carry mode, frame DMA addresses, page references, RQ references, or XSK metadata completion.
- Public functions include `mlx5e_xdp_handle`, `mlx5e_xdp_xmit`, `mlx5e_poll_xdpsq_cq`, `mlx5e_free_xdpsq_descs`, `mlx5e_xdp_mpwqe_complete`, and `mlx5e_set_xmit_fp`.
- `mlx5e_xdp_tx_enable`, `mlx5e_xdp_tx_disable`, `mlx5e_xdp_tx_is_enabled`, and `mlx5e_xdp_is_active` manipulate the state bits that gate XDP TX and XSK wakeup paths.
- `mlx5e_xdp_mpwqe_add_dseg` writes either inline payload or DMA data segments into an MPWQE session.

## Control Flow

XDP enablement sets `MLX5E_STATE_XDP_TX_ENABLED` and, when a BPF program is installed, also marks `MLX5E_STATE_XDP_ACTIVE`. TX functions queue completion metadata in `mlx5e_xdp_info_fifo`; CQ polling later pops these entries to release the right resource type. MPWQE transmission accumulates packet data segments until the session is full, then `mlx5e_xdp_mpwqe_complete` and `mlx5e_xmit_xdp_doorbell` publish work to hardware.

## Dependencies

The header depends on Linux XDP socket APIs, indirect-call wrappers, mlx5e core structures from `en.h`, and TX/RX helper definitions from `en/txrx.h`. The inline WQE helpers rely on mlx5 send WQE layouts, MPWQE session state, and DMA keys stored in `struct mlx5e_xdpsq`.

## Integration Points

This file is consumed by XDP core code, XSK RX/TX files, queue setup, and normal mlx5e TX/RX paths that need to run BPF programs or complete XDP SQ work. The declared `mlx5e_xdp_metadata_ops` and `mlx5e_xsk_tx_metadata_ops` connect mlx5e with kernel XDP metadata and AF_XDP TX metadata plumbing.

## Risks

The FIFO contract is compact but fragile: each mode pushes a different number and meaning of entries, so completion code must remain in lockstep with transmit code. Inline MPWQE thresholds affect both hardware load and descriptor accounting. State changes use `synchronize_net()` to make NAPI and wakeups observe disablement; removing that ordering would risk stale XDP transmissions.

## Test/Build Signals

Compile coverage comes from mlx5e builds with XDP and XSK enabled. Runtime signals include successful `ndo_xdp_xmit`, XDP_TX, XDP_REDIRECT, AF_XDP TX completion, and clean teardown with no leaked pages, DMA mappings, or UMEM completions. MPWQE stress should cover inline threshold transitions and doorbell publication.
