# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfd3/dp.c

## Purpose
This file implements the NFD3 datapath for NFP net devices. It owns SKB transmit, TX completion, RX buffer refill, RX packet processing, XDP_TX for the normal RX path, metadata parsing, checksum/hash/VLAN handling, NAPI polling, and the control-device transmit/receive datapath.

## Important APIs/Data Structures
- Public datapath functions include `nfp_nfd3_tx()`, `nfp_nfd3_tx_complete()`, `nfp_nfd3_rx_csum()`, `nfp_nfd3_parse_meta()`, `nfp_nfd3_poll()`, `nfp_nfd3_ctrl_tx_one()`, `nfp_nfd3_ctrl_poll()`, and `nfp_nfd3_rx_ring_fill_freelist()`.
- TX descriptors are `struct nfp_nfd3_tx_desc`; software TX state is `struct nfp_nfd3_tx_buf`.
- RX processing uses `struct nfp_net_rx_desc`, `struct nfp_net_rx_buf`, `struct nfp_meta_parsed`, `struct xdp_buff`, and ring state in `struct nfp_net_rx_ring`/`tx_ring`.
- Metadata fields include hash, mark, VLAN, port ID, checksum-complete, TLS resync, and IPsec SA index when enabled.

## Control Flow
- `nfp_nfd3_tx()` checks ring space, optionally prepares TLS and metadata prepend, maps the SKB head and fragments, fills descriptors, sets TSO/checksum/IPsec/VLAN flags, advances write pointers, and flushes queued writes when needed.
- `nfp_nfd3_tx_complete()` reads firmware completion pointers, unmaps head/fragment DMA mappings, consumes SKBs, updates stats, and wakes stopped netdev queues.
- RX polling reads completed descriptors, validates metadata length, parses metadata, optionally runs XDP, routes control or representor traffic by metadata port ID, builds SKBs, replaces RX buffers, applies checksum/VLAN/TLS/IPsec handling, and delivers through GRO or egress redirect.
- NAPI `nfp_nfd3_poll()` completes TX, polls RX, completes NAPI and unmasks interrupts, and feeds adaptive interrupt moderation.
- Control polling handles queued control TX under `r_vec->lock`, validates control metadata on RX, and passes control SKBs to `nfp_app_ctrl_rx()`.

## Dependencies
- Includes BPF trace, netdevice, bitfield, XFRM, NFP app/net/datapath/XSK/TLS/IPsec/crypto headers, and `nfd3.h`.
- Uses DMA mapping APIs, NAPI, XDP, GRO, checksum offload, VLAN strip helpers, TLS device helpers, IPsec helpers, representor lookup/stats, and queue-controller pointer access.
- Calls AF_XDP support when an XSK pool is attached to a RX ring.

## Integration Points
- Registered through `nfp_nfd3_ops` in `rings.c` as the datapath implementation for NFD3 devices.
- The normal data path integrates with Linux netdev `.ndo_start_xmit`, NAPI, XDP, TLS offload, IPsec offload, representor forwarding, and NFP app control messages.
- Metadata port IDs connect PF datapath packets to app control handling and representor netdevs.

## Risks
- TX metadata prepend changes SKB data offsets; TSO and checksum offsets must subtract `md_bytes` correctly.
- Gather DMA unwind must unmap exactly the descriptors already mapped and leave software descriptors consistent.
- RX buffer replacement failures require careful page ref handling because SKBs can share the same fragment being returned to the ring.
- XDP_TX reuses RX buffers through the XDP TX ring; ring fullness and completion ordering affect packet drops.
- Metadata parsing returns `true` for invalid/unknown conditions in this code path, so caller interpretation is subtle and must be preserved.

## Test/Build Signals
- Build coverage depends on combinations of XDP, TLS device, IPsec, IPv6, and AF_XDP configuration.
- Runtime signals include clean TX/RX under checksum, TSO, VLAN, metadata port redirect, control traffic, XDP_PASS/TX/DROP, TLS, and IPsec scenarios.
- Warning signals include TX ring busy, DMA map failures, oversized or invalid RX metadata, RX drops, control metadata mismatch, and TX/XDP ring corruption WARN_ONCE messages.
