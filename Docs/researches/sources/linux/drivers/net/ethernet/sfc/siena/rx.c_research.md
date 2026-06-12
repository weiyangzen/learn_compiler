# Research: sources/linux/drivers/net/ethernet/sfc/siena/rx.c

## Purpose
`rx.c` implements the RX packet completion and delivery path. It validates RX events, syncs DMA buffers, pipelines completed packets, handles XDP, builds SKBs or GRO frags, attaches timestamps, and delivers packets to the kernel or channel-specific handlers.

## Important APIs/Data Structures
- `efx_siena_rx_packet()` is the first-half RX completion handler called from NIC-specific event code.
- `__efx_siena_rx_packet()` is the second-half payload-touching handler invoked after header prefetch/pipelining.
- `efx_rx_mk_skb()` constructs an SKB from page-backed RX fragments.
- `efx_do_xdp()` runs an attached XDP program and handles PASS, TX, REDIRECT, DROP, ABORTED, and invalid actions.
- `efx_rx_deliver()` sets checksum/timestamp metadata and delivers via channel callback, RX list, or `netif_receive_skb()`.
- Uses `struct efx_rx_queue`, `struct efx_rx_buffer`, `struct efx_channel`, XDP buffer/frame types, and SKB metadata.

## Control Flow
`efx_siena_rx_packet()` increments RX packet counts, marks flags on the first buffer, validates fragment count and length, handles explicit discard paths, syncs DMA for all fragments, removes RX prefix from the first buffer, fixes the last fragment length, recycles pages, flushes any previously pipelined packet, and records the current packet index/fragment count in the channel.

`__efx_siena_rx_packet()` resolves prefix-encoded length if needed, diverts loopback self-test traffic, runs XDP, clears checksum-offload state if RX checksum is disabled, then chooses GRO for TCP packets without a channel receive hook or SKB delivery otherwise. It finally clears `rx_pkt_n_frags`.

XDP is only supported for single-fragment packets. On PASS it adjusts buffer offsets if the program moved data and restores the RX prefix. On TX/REDIRECT ownership either transfers to TX/redirect or the buffer is freed on failure. Drop paths update channel XDP counters and trace exceptions.

## Dependencies
- Includes Linux IP/IPv6/TCP/UDP, checksum, XDP, BPF trace, prefetch, socket, and module parameter headers.
- Includes local `net_driver.h`, `efx.h`, `rx_common.h`, `filter.h`, `nic.h`, `selftest.h`, and `workarounds.h`.
- Depends on `rx_common.c` for freeing/recycling buffers and GRO helper.
- Depends on `ptp.h` inline timestamp attach through included headers.
- Uses `efx_siena_xdp_tx_buffers()` and `efx_siena_loopback_rx_packet()` from neighboring driver code.

## Integration Points
- NIC event processing calls `efx_siena_rx_packet()` when RX completion events arrive.
- NAPI/channel processing calls the NIC type `rx_packet` hook, which ultimately invokes `__efx_siena_rx_packet()`.
- PTP timestamping integrates through `efx_rx_skb_attach_timestamp()`.
- XDP integrates with `efx->xdp_prog`, XDP TX queues, and redirect infrastructure.
- Channel-specific `receive_skb` hooks allow PTP or other special channels to intercept delivered SKBs.

## Risks
- Fragment validation is critical; incorrect fragment counts or lengths can lead to bad DMA sync/free behavior.
- XDP drops all multi-fragment packets when an XDP program is attached.
- XDP PASS with data offset changes must preserve the RX prefix for later metadata consumers.
- The RX path assumes completions consume buffers in queue order.
- SKB allocation failure drops packets and increments `n_rx_noskb_drops`.

## Test/Build Signals
- Build validates XDP/BPF and networking API usage.
- Runtime signals include correct RX under normal MTU and jumbo/scatter, no overlength warnings, working RX checksum/GRO, loopback self-test packet receipt, XDP PASS/TX/REDIRECT/DROP counters, and PTP timestamps when enabled.
