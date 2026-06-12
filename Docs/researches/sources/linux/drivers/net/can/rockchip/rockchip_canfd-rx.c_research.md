# Research: sources/linux/drivers/net/can/rockchip/rockchip_canfd-rx.c

## Purpose
Implements Rockchip CAN FD receive handling, including FIFO decoding, timestamped skb creation, self-reception TX completion filtering, and erratum workarounds for unreliable FIFO counters and mangled extended-frame transmission.

## Important APIs/Data Structures
- `struct rkcanfd_fifo_header` holds RX FIFO frameinfo, CAN ID, and timestamp words.
- `rkcanfd_fifo_header_to_cfd_header()` converts hardware headers into `struct canfd_frame`.
- `rkcanfd_rxstx_filter()` matches self-received frames against pending echo skbs and handles erratum 6 retry/completion logic.
- `rkcanfd_handle_rx_int()` drains RX FIFO entries and queues skbs through CAN RX offload.

## Control Flow
On RX interrupt, the core calls `rkcanfd_handle_rx_int()`. It reads the hardware FIFO count and loops over entries. Each entry reads the header and payload, rejects an all-equal header as erratum 5 empty-FIFO evidence, converts the header to CAN/CAN FD metadata, allocates an skb, copies payload, applies hardware timestamp conversion, and queues the skb to the offload path. If self-reception is active and a TX echo skb is pending, `rkcanfd_rxstx_filter()` can treat the RX frame as TX completion or retry a corrupted extended frame.

## Dependencies
Uses CAN frame conversion helpers, CAN RX offload, netdevice queue helpers, u64 stats, and TX helpers declared in `rockchip_canfd.h`.

## Integration Points
Called only from the interrupt handler in `rockchip_canfd-core.c`. It calls `rkcanfd_handle_tx_done_one()`, `rkcanfd_xmit_retry()`, and `rkcanfd_skb_set_timestamp()` from sibling objects.

## Risks
RX FIFO count is known unreliable on affected rk3568 variants, so header validation is required to avoid delivering stale frames. Self-RX matching depends on echo skb integrity and exact frame comparisons. Payload reads assume hardware delivers data in 32-bit words aligned with CAN FD payload layout.

## Test/Build Signals
Runtime tests should include classical and CAN FD RX, hardware timestamp visibility, high-load RX to exercise FIFO count erratum handling, local loopback/self-RX traffic, and extended-ID TX under erratum 6 reproduction scenarios with `ethtool -S` counter changes.
