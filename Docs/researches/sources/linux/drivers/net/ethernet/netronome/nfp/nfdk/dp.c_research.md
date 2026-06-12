# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfdk/dp.c

## Purpose
This file implements the NFDK datapath for Netronome/Corigine NFP network devices. It is the packet fast path behind the NFDK `nfp_dp_ops`: normal netdev transmit, TX completion, RX processing, XDP TX recycling, NAPI polling, and the control-vNIC tasklet path.

## Important APIs and Data Structures
- `nfp_nfdk_tx()` is the netdev TX entry point used by the NFDK netdev ops through common glue.
- `nfp_nfdk_poll()` is the NAPI poll function registered through `nfp_nfdk_ops`.
- `nfp_nfdk_ctrl_tx_one()` and `nfp_nfdk_ctrl_poll()` implement control-vNIC message traffic.
- `nfp_nfdk_rx_ring_fill_freelist()` gives preallocated RX buffers to firmware.
- `struct nfp_nfdk_tx_desc` and `struct nfp_nfdk_tx_buf` come from `nfdk.h`; this file fills descriptors and tracks DMA mappings/SKBs.
- `struct nfp_net_rx_desc`, `struct nfp_meta_parsed`, `struct nfp_net_rx_ring`, `struct nfp_net_tx_ring`, and `struct nfp_net_r_vector` come from `nfp_net.h`.

## Control Flow
Transmit starts by checking ring space, preparing metadata for hardware port mux, VLAN insertion, and optional IPsec, then splitting the skb head/frags into NFDK descriptors. GSO packets get a metadata descriptor plus a TSO descriptor. The function updates software write pointers, may stop the netdev queue, and kicks QCP via `nfp_net_tx_xmit_more_flush()`.

TX completion reads the firmware completion pointer, walks software TX buffers from `rd_p`, unmaps DMA, consumes SKBs, updates stats, and wakes stopped queues when space returns. Closed descriptor blocks are represented by a `NULL` SKB and skipped as NOP padding.

RX polling walks descriptors with the DD bit set, computes metadata and packet offsets, parses metadata fields, optionally runs XDP, routes control-port metadata to app control handlers, maps representor port IDs to netdevs, builds an skb, replaces the consumed DMA buffer, applies checksum/hash/VLAN/IPsec metadata, and either GROs locally or re-injects redirected egress traffic. XDP_TX reuses RX buffers by building TX descriptors on the XDP ring and later recycles them in `nfp_nfdk_xdp_complete()`.

The NAPI poll sequence completes TX, then RX, completes NAPI and unmasks the interrupt if under budget, and feeds net DIM samples for adaptive RX/TX coalescing. Control polling uses a tasklet, locked queued TX, completion, control RX budget, and IRQ unmask/reschedule behavior.

## Dependencies
This file depends on Linux networking, DMA, NAPI, XDP, VLAN, checksum, XFRM/IPsec, and BPF tracing APIs. Internal dependencies include `nfp_app` for port/control message dispatch, `nfp_net`/`nfp_net_dp` for ring and BAR helpers, `crypto` helpers for TLS/IPsec, and `nfdk.h` for descriptor layout.

## Integration Points
`rings.c` publishes these functions through `nfp_nfdk_ops`. `nfp_net_common.c` selects NFDK ops based on firmware ABI, registers NAPI/tasklets, opens rings, and uses this file for live traffic. Application modules receive control traffic through `nfp_app_ctrl_rx()` and raw data-queue control traffic through `nfp_app_ctrl_rx_raw()`. Representor redirection uses `nfp_app_dev_get()` and `nfp_repr_inc_rx_stats()`.

## Risks
Descriptor accounting is high risk: block-boundary padding, `data_pending`, GSO metadata, and fragment splitting must stay synchronized with completion accounting. DMA error unwinding is delicate and appears to have a fragile loop condition in the fragment unmap path. RX metadata parsing trusts firmware-provided field order and lengths; malformed metadata causes drops. XDP TX depends on lower pointer bits in `nfp_nfdk_tx_buf` and strict two-slot recycling. The control path is limited to linear SKBs and has a hard RX budget.

## Test and Build Signals
Compile coverage requires NFDK-enabled NFP driver builds, with extra branches under `CONFIG_NFP_NET_IPSEC`, `CONFIG_TLS_DEVICE`, and XDP support. Runtime signals include successful interface open/traffic, queue stop/wake behavior, NAPI budget completion, XDP_PASS/XDP_DROP/XDP_TX, representor/control messages, IPsec/TLS offload traffic, and absence of WARN_ONCE reports for ring corruption or descriptor overflow.
