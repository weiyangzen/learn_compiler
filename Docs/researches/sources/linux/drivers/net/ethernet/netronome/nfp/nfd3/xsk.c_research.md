# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfd3/xsk.c

## Purpose
This file implements the NFD3 AF_XDP zero-copy datapath. It receives packets from XSK-backed RX rings, runs XDP programs, converts selected packets to SKBs, supports XDP_TX and XDP_REDIRECT, transmits user-provided XSK TX descriptors, completes XSK/XDP TX work, and provides the NAPI poll function for XSK mode.

## Important APIs/Data Structures
- Public functions are `nfp_nfd3_xsk_tx_free()` and `nfp_nfd3_xsk_poll()`.
- Core helpers include `nfp_nfd3_xsk_rx()`, `nfp_nfd3_xsk_rx_skb()`, `nfp_nfd3_xsk_tx_xdp()`, `nfp_nfd3_xsk_complete()`, and `nfp_nfd3_xsk_tx()`.
- Uses `struct xsk_buff_pool`, `struct xdp_desc`, `struct nfp_net_xsk_rx_buf`, `struct nfp_nfd3_tx_buf`, `struct nfp_nfd3_tx_desc`, and `struct nfp_meta_parsed`.

## Control Flow
- XSK RX polls completed RX descriptors, checks buffer starvation, validates metadata, adjusts the XDP buffer to packet data, parses metadata, and handles port-ID control or representor traffic before running XDP.
- XDP actions are handled as follows: PASS builds an SKB and GROs it, TX writes an NFD3 TX descriptor from the received XSK buffer, REDIRECT calls `xdp_do_redirect()`, DROP/ABORTED frees or drops through XSK helpers.
- RX completion refills the XSK RX freelist, flushes XDP redirects, and flushes TX write pointers if XDP_TX queued descriptors.
- XSK TX pulls batches from the userspace TX ring with `xsk_tx_peek_desc()`, syncs DMA, writes descriptors, advances the TX ring, releases descriptors, and rings the queue-controller write pointer.
- `nfp_nfd3_xsk_poll()` combines XSK RX, normal TX completion, XSK/XDP completion, XSK TX submission, NAPI completion, and interrupt unmasking.

## Dependencies
- Includes BPF trace, netdevice, NFP app/net/datapath/XSK headers, and `nfd3.h`.
- Relies on `nfp_nfd3_parse_meta()`, `nfp_nfd3_rx_csum()`, `nfp_nfd3_tx_complete()`, NFP XSK buffer helpers, XDP redirect APIs, AF_XDP DMA sync/completion APIs, and representor lookup/stats.

## Integration Points
- Registered as `xsk_poll` through `nfp_nfd3_ops` in `rings.c`.
- Shares NFD3 TX descriptors and TX buffer state with normal datapath completion/reset code.
- Metadata port IDs can divert packets to control handling or representor SKB receive instead of XDP program processing.
- XSK TX completion informs userspace via `xsk_tx_completed()`.

## Risks
- AF_XDP mode assumes dynamic metadata layout. Incorrect metadata length or pointer adjustment can corrupt XDP buffer boundaries.
- RX starvation is detected when `rd_p >= wr_p`; persistent starvation drops packets and logs warnings.
- `is_xsk_tx` distinguishes received buffers recycled through XDP_TX from userspace TX descriptors; wrong classification can free the wrong buffer type or complete the wrong count.
- XDP_REDIRECT requires `xdp_do_flush()` when any redirect succeeds; missing the flush can strand redirected packets.
- The poll function uses `skbs` rather than packet count for `napi_complete_done()`, which is intentional for mixed XDP/SKB processing but easy to misread.

## Test/Build Signals
- Runtime coverage should include AF_XDP zero-copy RX/TX, XDP_PASS, XDP_TX, XDP_REDIRECT, XDP_DROP, metadata port redirect to representors, and control packet handling.
- Failure signals include "Starved of RX buffers", "Oversized RX packet metadata", "Invalid RX packet metadata", XDP exception traces, and XDP TX ring corruption warnings from completion.
- Build signals require AF_XDP/XDP-enabled kernel configurations with all NFD3 callbacks resolved.
