# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_fdma.c

## Purpose
This file implements LAN969x-specific FDMA allocation, receive polling, transmit injection, and teardown. Unlike the older common Sparx5 FDMA path, it uses page-pool-backed RX pages and per-transmit DMA mappings while still reusing the shared FDMA descriptor API and common Sparx5 injection-mode setup.

## Important APIs/Data Structures
- `lan969x_fdma_init()` and `lan969x_fdma_deinit()` are installed in `lan969x_ops`.
- `lan969x_fdma_napi_poll()` is the NAPI poll routine for RX processing and TX completion cleanup.
- `lan969x_fdma_xmit()` injects an skb with an IFH prefix and FCS space.
- `struct sparx5_rx` holds the RX `fdma`, page pool, and page matrix.
- `struct sparx5_tx` holds the TX `fdma` and `sparx5_tx_buf` array with DMA address, skb, netdev, PTP, and used state.

## Control Flow
Initialization sets up RX/TX FDMA descriptors, calls common FDMA injection-mode configuration, sets a 64-bit DMA mask, allocates page-pool/coherent RX resources and coherent TX resources, then resets the FDMA block.

RX datapointer callbacks allocate pages from the page pool and provide DMA addresses to FDMA descriptors. NAPI polling first clears completed TX buffers, then consumes completed RX descriptors, builds skbs around page-backed buffers, parses IFH metadata, applies timestamping and bridge offload marks, submits skbs through GRO, advances descriptor indices, reloads reusable DCBs, and reenables interrupts when the budget is not exhausted.

TX finds a free DCB, expands skb head/tailroom if needed, pushes the IFH, appends FCS space, maps the skb for DMA, records completion state, marks PTP packets, programs descriptor status, advances the FDMA ring, and reloads the channel.

## Dependencies
- Page-pool helpers from `<net/page_pool/helpers.h>`.
- Common Sparx5 state, registers, port helpers, IFH parsing, PTP receive timestamping, and FDMA injection mode.
- Shared FDMA descriptor API from `fdma_api.h`.
- DMA mapping and NAPI/GRO kernel networking facilities.

## Integration Points
- `lan969x.c` wires these functions into `lan969x_ops`; common FDMA start/stop uses `ops->fdma_poll`.
- `sparx5_fdma_injection_mode()` and `sparx5_fdma_reload()` are reused from the common Sparx5 FDMA file.
- TX timestamp handling coordinates with the PTP path through `SPARX5_SKB_CB(skb)->rew_op` and later completion.
- Received frames are delivered to the source port netdev discovered from the IFH.

## Risks
- `lan969x_fdma_rx_alloc()` leaks the page pool if `fdma_alloc_coherent()` fails after pool creation.
- TX mapping failure returns `-ENOMEM` after IFH/FCS modifications to the skb, so callers must treat the skb state carefully.
- `lan969x_fdma_free_pages()` assumes every page slot was allocated; partial allocation failure paths may need scrutiny.
- TX completion does not consume PTP skbs, relying on timestamp completion paths to free them.
- Ring handling assumes `fdma->n_dcbs` is a power of two when reloading DCB indices.

## Test/Build Signals
- Build requires `CONFIG_LAN969X_SWITCH` and selected `PAGE_POOL`.
- Runtime tests should include RX/TX traffic, GRO delivery, bridge offload forwarding marks, RXFCS behavior, page-pool recycle stress, and TX ring-full behavior.
- Timestamped TX traffic should be tested with PTP enabled to verify PTP skb ownership.
- DMA API debug and page-pool leak checks are useful for allocation and teardown paths.
