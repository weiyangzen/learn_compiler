# Research: sources/linux/drivers/net/ethernet/sfc/rx.c

## Purpose
This file implements the second half of the SFC RX datapath: validating completed RX events, preparing received buffers, running XDP, constructing SKBs or GRO frags, attaching metadata such as checksum and timestamps, and delivering packets to the stack or channel-specific consumers.

## Important APIs/Data Structures
- `efx_rx_packet()` is called by hardware event code with ring index, fragment count, length, and packet flags.
- `__efx_rx_packet()` completes the deferred/pipelined packet delivery.
- `efx_rx_mk_skb()` builds an SKB with copied header data and page frags.
- `efx_do_xdp()` runs an attached XDP program and handles PASS, TX, REDIRECT, DROP, and ABORTED outcomes.
- It uses `struct efx_rx_queue`, `struct efx_rx_buffer`, and per-channel fields `rx_pkt_n_frags` and `rx_pkt_index`.

## Control Flow
`efx_rx_packet()` validates fragment counts and lengths, marks bad packets for discard, syncs DMA buffers for CPU access, adjusts offsets past the RX prefix, syncs tail fragments, recycles pages, flushes any previously pipelined packet, and records the current packet for later processing. Discarded packets flush the pipeline and free/recycle buffers immediately.

`__efx_rx_packet()` reads prefix-provided length if necessary, handles loopback self-test delivery, updates RX byte/packet counters, runs XDP, disables checksum-complete flags when RX checksum offload is disabled, and then chooses GRO for TCP packets or SKB delivery otherwise. XDP PASS may adjust packet headroom; XDP TX/REDIRECT transfer or free buffer ownership and suppress normal delivery.

## Dependencies
The file depends on Linux skb, GRO, XDP, checksum, IP/UDP/TCP headers, DMA sync helpers from `rx_common.h`, filter definitions, NIC feature flags, and SFC TX/XDP helpers such as `efx_xdp_tx_buffers()`.

## Integration Points
Hardware-specific event processing calls `efx_rx_packet()`, and channel processing later calls `__efx_rx_packet()` through the RX flush pipeline. PTP timestamping is integrated through `efx_rx_skb_attach_timestamp()`. Channel types can intercept delivered SKBs via `channel->type->receive_skb`, which is used by PTP.

## Risks
The XDP path only supports single-fragment packets; fragmented packets are dropped when XDP is active. Length validation and prefix length handling protect against hardware/firmware bugs that could otherwise produce invalid SKBs. Buffer ownership changes are subtle: XDP TX/REDIRECT and SKB/GRO delivery must null page pointers correctly to avoid double frees or leaks.

## Test/Build Signals
Runtime coverage should include normal RX, scatter/gather RX, prefix-length RX, checksum offload toggling, GRO delivery, channel-specific receive hooks, loopback self-test, XDP PASS/TX/REDIRECT/DROP/error paths, overlength events, zero-length prefix drops, and PTP RX timestamp attachment.
