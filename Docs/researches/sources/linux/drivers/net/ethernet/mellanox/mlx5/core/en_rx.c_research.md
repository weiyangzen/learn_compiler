# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_rx.c

## Purpose

`en_rx.c` is the mlx5 Ethernet receive datapath. It owns receive CQ polling, CQE decompression, receive WQE/MPWQE refill and teardown, page-pool backed buffer accounting, CQE-to-SKB construction, XDP/AF_XDP handoff, hardware GRO/SHAMPO handling, checksum/LRO/timestamp/VLAN/mark completion, representor/IPoIB/trap receive variants, and RQ handler selection.

The file is performance-critical: most helpers are static or inline, dispatch uses `INDIRECT_CALL_*`, and state is carried in `struct mlx5e_rq`, `struct mlx5e_cq`, `struct mlx5e_mpw_info`, `struct mlx5e_wqe_frag_info`, and per-RQ stats.

## Important APIs and Data Structures

- `mlx5e_rx_handlers_nic`, `mlx5e_rx_handlers_rep`, and `mlx5i_rx_handlers` publish receive handler tables used by the profile/RQ setup path.
- `mlx5e_rq_set_handlers()` selects cyclic RQ versus linked-list striding RQ operations, linear versus nonlinear SKB builders, AF_XDP builders, SHAMPO handlers, `post_wqes`, and `dealloc_wqe`.
- `mlx5e_poll_rx_cq()` is the NAPI-facing RX CQ poller. It chooses basic versus enhanced mini-CQE decompression, flushes pending SHAMPO GRO SKBs, completes XDP RX polling, updates CQ doorbells, and returns work done.
- `mlx5e_post_rx_wqes()` refills cyclic receive WQEs; `mlx5e_post_rx_mpwqes()` refills striding MPWQEs using ICOSQ UMR WQEs.
- `mlx5e_poll_ico_cq()` consumes ICOSQ completions, including RX UMR completions that release MPWQEs for posting.
- `mlx5e_skb_from_cqe_linear()`, `mlx5e_skb_from_cqe_nonlinear()`, `mlx5e_skb_from_cqe_mpwrq_linear()`, and `mlx5e_skb_from_cqe_mpwrq_nonlinear()` convert DMA-backed receive buffers into SKBs or let XDP consume the packet.
- `mlx5e_handle_rx_cqe()`, `mlx5e_handle_rx_cqe_mpwrq()`, and `mlx5e_handle_rx_cqe_mpwrq_shampo()` are the primary packet completion handlers.
- Core data structures include `struct mlx5e_rq`, `struct mlx5e_rq_stats`, `struct mlx5e_cq_decomp`, `struct mlx5e_frag_page`, `struct mlx5e_wqe_frag_info`, `struct mlx5e_mpw_info`, `struct mlx5e_mpw_linear_info`, `struct mlx5_cqe64`, cyclic `struct mlx5_wq_cyc`, linked-list `struct mlx5_wq_ll`, and page-pool `netmem_ref`.

## Control Flow

RX work starts when NAPI calls `mlx5e_poll_rx_cq()`. If the RQ is disabled, it returns immediately. Otherwise it processes either enhanced mini-CQE compression via `mlx5e_rx_cq_process_enhanced_cqe_comp()` or basic compression via `mlx5e_rx_cq_process_basic_cqe_comp()`. Both paths dispatch each decompressed or uncompressed CQE through `rq->handle_rx_cqe`.

For cyclic WQs, `mlx5e_handle_rx_cqe()` maps the CQE WQE counter to a fragment descriptor, handles error CQEs through recovery reporting, builds an SKB using the configured builder, completes common RX metadata, applies TC metadata if present, submits the packet through `napi_gro_receive()`, and pops the cyclic WQ entry.

For striding RQ, `mlx5e_handle_rx_cqe_mpwrq()` computes consumed strides, page index, and offset from the CQE. Filler CQEs only update filler counters. Normal CQEs build a linear or nonlinear SKB from the MPWQE pages, complete metadata, optionally apply TC chain metadata, submit to GRO, and pop the linked-list WQ only after all strides in that MPWQE are consumed.

SHAMPO/hardware GRO uses `mlx5e_handle_rx_cqe_mpwrq_shampo()`. It maintains an in-progress SKB in `rq->hw_gro_data->skb`, appends data fragments as matching CQEs arrive, tracks GRO segment count, updates TCP/UDP/IP headers before flush, and flushes on CQE flush indication, flow mismatch, size limit, or at poll completion.

Buffer refill runs separately from CQE consumption. Cyclic RQs refill missing WQEs from the page pool or AF_XDP fill ring, publish descriptors with a DMA write barrier, and update the WQ doorbell. Striding RQs allocate page arrays, prepare UMR WQEs on the ICOSQ, notify hardware, and later post completed MPWQEs once ICOSQ CQEs report UMR completion.

## Dependencies

The file depends on Linux networking primitives (`sk_buff`, NAPI GRO, checksum helpers, VLAN parsing, XDP, AF_XDP, page_pool/netmem), mlx5 core CQ/WQ/doorbell helpers, and many mlx5e subsystem headers. Acceleration hooks include TLS (`en_accel/ktls_txrx.h`), IPsec, MACsec, PSP, TC offload, representors, devlink traps, IPoIB, XSK RX, and health/recovery.

Build-time feature gates affect behavior: `CONFIG_MLX5_ESWITCH` enables representor handlers, `CONFIG_MLX5_CORE_IPOIB` enables IPoIB receive handling, and TLS/IPsec/MACsec/XDP related configuration affects offload and stats paths.

## Integration Points

- Profiles install RX handler tables consumed by `mlx5e_rq_set_handlers()`.
- NAPI calls `mlx5e_poll_rx_cq()` and TX/RX maintenance paths call `mlx5e_post_rx_wqes()`, `mlx5e_post_rx_mpwqes()`, and `mlx5e_poll_ico_cq()`.
- `en_stats.c` aggregates counters incremented here through `struct mlx5e_rq_stats`.
- XDP and AF_XDP are integrated through `rq->xdp_prog`, `mlx5e_xdp_handle()`, `mlx5e_xdp_rx_poll_complete()`, and XSK-specific SKB builders/refill helpers.
- TC/representor datapaths integrate through `mlx5e_tc_update_skb_nic()` and `mlx5e_rep_tc_receive()`.
- Devlink trap receive uses `mlx5e_rq_set_trap_handlers()` and reports captured packets with `mlx5_devlink_trap_report()`.
- Recovery integrates with `rq->recover_work`, ICOSQ recovery work, and error CQE dump helpers.

## Risks

- Page-pool and netmem reference accounting is delicate. Incorrect `frags`, skip-release bits, or XDP consumed-page handling can cause leaks, double free, or DMA reuse while still referenced.
- CQE decompression must keep CQ owner bits, consumer counters, budget handling, and title CQE state consistent. Breaking a compression session across budget boundaries can corrupt packet handling or NAPI progress.
- MPWQE/UMR flow depends on ICOSQ completion ordering. Doorbell, `dma_wmb()`, `wmb()`, and `umr_in_progress` accounting are correctness barriers, not just performance details.
- Checksum completion has protocol exceptions for LRO, TLS, PSP, SCTP, short padded frames, VLAN headers, tunneled packets, and full-CQE checksum mode.
- SHAMPO mutates packet headers after aggregation; stale flow keys, wrong second IPv4 ID handling, or missed flushes can produce invalid GRO SKBs.
- Feature combinations create a large matrix: XDP plus nonlinear SKBs, AF_XDP, representors, PTP timestamps, TC metadata, offloads, and IPoIB each alter packet ownership or metadata.

## Test and Build Signals

- Compile coverage should include configurations with and without `CONFIG_MLX5_ESWITCH`, `CONFIG_MLX5_CORE_IPOIB`, `CONFIG_MLX5_EN_TLS`, `CONFIG_MLX5_EN_IPSEC`, and `CONFIG_MLX5_MACSEC` where applicable.
- Runtime signals include RX packet/byte counters, `rx_buff_alloc_err`, `rx_wqe_err`, `rx_mpwqe_filler_*`, `rx_oversize_pkts_sw_drop`, CQE compression counters, XDP/XSK counters, GRO/LRO counters, and page-pool allocation/recycle counters.
- Functional validation should exercise cyclic RQ, MPWQE, SHAMPO/hardware GRO, XDP drop/redirect/TX/pass, AF_XDP zero-copy, VLAN stripped packets, checksum modes, LRO, PTP RX timestamps, representor RX, and devlink trap capture.
- Error-path validation should include RX error CQEs, ICOSQ bad completions, allocation failure during refill, XSK fill-ring exhaustion, and recovery work scheduling.
