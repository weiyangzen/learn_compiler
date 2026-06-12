# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_txrx_common.h

## Purpose
`ixgbe_txrx_common.h` declares shared Tx/Rx helpers used across ixgbe packet-processing implementations, especially XDP and AF_XDP zero-copy paths. It centralizes common XDP action bits, default transmit descriptor command flags, packet receive helpers, queue rearming, ring enable/disable, XSK pool setup, zero-copy cleanup, wakeup, and ring statistics update prototypes.

## Important APIs and Data Structures
- XDP result flags are `IXGBE_XDP_PASS`, `IXGBE_XDP_CONSUMED`, `IXGBE_XDP_TX`, `IXGBE_XDP_REDIR`, and `IXGBE_XDP_EXIT`.
- `IXGBE_TXD_CMD` combines `IXGBE_TXD_CMD_EOP` and `IXGBE_TXD_CMD_RS` for normal transmit descriptor command setup.
- XDP/packet helpers include `ixgbe_xmit_xdp_ring`, `ixgbe_cleanup_headers`, `ixgbe_process_skb_fields`, `ixgbe_rx_skb`, `ixgbe_xdp_ring_update_tail`, and `ixgbe_xdp_ring_update_tail_locked`.
- Queue/ring helpers include `ixgbe_irq_rearm_queues`, `ixgbe_txrx_ring_disable`, and `ixgbe_txrx_ring_enable`.
- AF_XDP helpers include `ixgbe_xsk_pool`, `ixgbe_xsk_pool_setup`, `ixgbe_alloc_rx_buffers_zc`, `ixgbe_clean_rx_irq_zc`, `ixgbe_xsk_clean_rx_ring`, `ixgbe_clean_xdp_tx_irq`, `ixgbe_xsk_wakeup`, and `ixgbe_xsk_clean_tx_ring`.
- Stats helpers include `ixgbe_update_tx_ring_stats` and `ixgbe_update_rx_ring_stats`.

## Control Flow
The header defines no executable control flow, but the function grouping reflects the datapath sequence: receive descriptors become skbs or XDP frames, headers and skb metadata are processed, packets are handed to the stack, XDP TX/redirect paths update ring tails, interrupts are rearmed, and AF_XDP zero-copy rings are filled, cleaned, woken, and accounted.

## Dependencies
This header depends on ixgbe core types such as `struct ixgbe_ring`, `struct ixgbe_q_vector`, `struct ixgbe_adapter`, and `union ixgbe_adv_rx_desc`, plus Linux networking types such as `struct sk_buff`, `struct xdp_frame`, `struct xsk_buff_pool`, and integer types. It also expects transmit descriptor command macros from ixgbe hardware headers.

## Integration Points
The declarations are consumed by ixgbe Tx/Rx implementation files that split common logic from legacy and zero-copy paths. XDP setup and AF_XDP ndo paths rely on the XSK helpers. NAPI receive cleanup, transmit cleanup, and interrupt moderation paths call the ring and stats helpers.

## Risks
- XDP action bits are used as flags; callers must not compare compound results as if they were single enum values except for `IXGBE_XDP_PASS`.
- Zero-copy helpers require correct pool-to-ring mapping and cleanup ordering to avoid buffer leaks or use-after-free.
- Ring disable/enable functions affect live queues and must be coordinated with NAPI, interrupts, and XSK state.
- Stats helpers must update per-ring and q-vector counters consistently across normal, XDP, and zero-copy paths.

## Test and Build Signals
Build signals include XDP, AF_XDP, and standard ixgbe Tx/Rx object compilation. Runtime validation should cover XDP_PASS, XDP_TX, XDP_REDIRECT, AF_XDP pool attach/detach, zero-copy receive and transmit cleanup, queue wakeups, ring disable/enable during XSK setup, interrupt rearming, and per-ring packet/byte statistics.
