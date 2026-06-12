# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/rx.c

## Purpose

This file implements the AF_XDP zero-copy RX data path for mlx5e. It allocates XSK frames into legacy and multi-packet RX WQEs, programs UMR mappings for striding RQ modes, runs XDP on received UMEM-backed packets, and constructs SKBs for XDP_PASS by copying data out of UMEM.

## Important APIs/Data Structures

- `mlx5e_xsk_alloc_rx_mpwqe` allocates a full MPWQE worth of XSK frames and emits an ICOSQ UMR WQE using MTT, KSM, or KLM entries depending on MPWRQ UMR mode.
- `mlx5e_xsk_alloc_rx_wqes_batched` and `mlx5e_xsk_alloc_rx_wqes` allocate XSK frames for cyclic WQEs and place DMA addresses into RX descriptors.
- `mlx5e_xsk_skb_from_cqe_mpwrq_linear` and `mlx5e_xsk_skb_from_cqe_linear` process CQEs, prepare `mlx5e_xdp_buff`, run XDP, mark frames that XDP consumed, and return an SKB only for XDP_PASS.
- `xsk_buff_to_mxbuf` relies on layout compatibility between `xdp_buff_xsk` and `struct mlx5e_xdp_buff`.

## Control Flow

RX allocation first checks whether the XSK pool can provide enough frames. MPWQE allocation batches frames, fills UMR translation entries, records per-frame RQ pointers, clears release skip state, and queues a UMR WQE on the ICOSQ. Legacy allocation either batches across ring wrap or allocates frame by frame, then writes the frame DMA address plus headroom into each WQE. On completion, the CQE handler converts the XSK buffer to mlx5e XDP context, sets packet size, syncs DMA for CPU, runs the installed XDP program, and either lets XDP consume/recycle the frame or copies XDP_PASS data into a newly allocated SKB.

## Dependencies

The file depends on `rx.h`, `en/xdp.h`, XSK driver APIs, Linux BPF filter types, mlx5 cyclic work queues, ICOSQ UMR posting, MPWRQ metadata, and mlx5e RX descriptor layouts. It also depends on the XDP handler declared in `xdp.h`.

## Integration Points

This is called from mlx5e RX refill and CQE handling when a channel has an active XSK RQ. It interacts with XDP program execution, XSK UMEM frame recycling and reuse rings, ICOSQ UMR completion, RX statistics, and normal SKB delivery for XDP_PASS.

## Risks

UMR mode selection changes the number and type of translation entries per frame; wrong offsets or entry counts can corrupt DMA mappings. The code assumes XSK frames map one packet and that certain offsets are zero, guarded by `WARN_ON_ONCE`. XDP ownership is subtle: consumed frames must be excluded from normal release while XDP_PASS frames must be recycled after copying.

## Test/Build Signals

Build signals require AF_XDP, XDP, and mlx5e striding and cyclic RQ support. Runtime validation should cover aligned, unaligned, triple, and oversized MPWRQ modes, batched allocation across ring wrap, XDP_DROP, XDP_TX, XDP_REDIRECT, XDP_PASS, oversized packet drop, and SKB allocation failure counters.
