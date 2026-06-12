# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/xdp.c

## Purpose
Implements mlx5e XDP and AF_XDP transmit support. It computes XDP MTU limits, runs XDP programs on RX packets, handles XDP_TX and XDP_REDIRECT, builds regular and multi-packet XDP WQEs, exports XDP metadata, completes XDP SQ CQEs, frees outstanding descriptors, and provides the ndo-style `mlx5e_xdp_xmit` path.

## Important APIs/Data Structures
Public APIs include `mlx5e_xdp_max_mtu`, `mlx5e_xdp_handle`, `mlx5e_xdp_mpwqe_complete`, `mlx5e_poll_xdpsq_cq`, `mlx5e_free_xdpsq_descs`, `mlx5e_xdp_xmit`, `mlx5e_xdp_rx_poll_complete`, and `mlx5e_set_xmit_fp`. Exported metadata operation tables are `mlx5e_xdp_metadata_ops` and `mlx5e_xsk_tx_metadata_ops`.

Important internal state includes XDP SQ WQE info, `mlx5e_xmit_data`/fragment wrappers from `txrx.h`, the XDP info FIFO that records completion ownership mode, MPWQE session state, and RSS hash type mapping tables.

## Control Flow
On RX, `mlx5e_xdp_handle` runs the BPF program. `XDP_PASS` leaves the packet for the normal stack. `XDP_TX` converts the buffer to an `xdp_frame`, maps or syncs DMA depending on page-pool versus XSK memory, posts it to the XDP SQ, and records completion info. `XDP_REDIRECT` invokes `xdp_do_redirect` and defers flush. Drop and abort update stats and trace exceptions.

Transmit can use MPWQE or regular WQE function pointers selected by `mlx5e_set_xmit_fp`. MPWQE batches single-buffer packets into an enhanced MPWQE session and falls back to regular WQEs for unsupported fragmented cases. Regular WQE transmit handles inline minimums, DMA segments, fragments, stop-room checks, metadata requests, producer index updates, and doorbell state.

Completion polling consumes CQEs, walks WQE info until the CQE counter is reached, frees descriptors according to XDP info mode, recycles page-pool pages, returns frames in bulk, completes XSK TX metadata, updates XSK completions, and advances SQ consumer counter. Poll completion closes pending MPWQE sessions, rings the doorbell, and flushes redirects.

## Dependencies
Depends on BPF/XDP core, AF_XDP socket driver APIs, page-pool helpers, mlx5e TX/RX helpers, CQ/WQ primitives, XDP metadata APIs, XSK TX metadata APIs, DMA mapping, and CQE timestamp/RSS/VLAN fields.

## Integration Points
RX CQ processing calls `mlx5e_xdp_handle` and `mlx5e_xdp_rx_poll_complete`. Netdevice XDP xmit calls `mlx5e_xdp_xmit`. Channel setup selects MPWQE or regular transmit through `mlx5e_set_xmit_fp`. Metadata callbacks expose hardware timestamp, RSS hash/type, and VLAN tag to BPF/XDP consumers and AF_XDP completion metadata.

## Risks
The code must distinguish page-pool, XSK UMEM, external redirect frames, and fragmented frames to choose the right DMA mapping and completion path. MPWQE cannot send multi-fragment packets and must close sessions before fallback. Queue stop-room and NOP padding must prevent WQE page-boundary violations. Completion order must update CQ DB before SQ consumer counter. XDP metadata depends on features such as RX hash and hardware timestamp being enabled.

## Test/Build Signals
Runtime tests should cover XDP_PASS, XDP_DROP, XDP_ABORTED, XDP_TX, XDP_REDIRECT, ndo `xdp_xmit`, fragmented XDP frames, AF_XDP zero-copy TX, timestamp/hash/VLAN metadata, MPWQE and regular WQE modes, queue-full behavior, and descriptor cleanup on channel close. Build coverage requires BPF, XDP, page-pool, and AF_XDP interfaces.
