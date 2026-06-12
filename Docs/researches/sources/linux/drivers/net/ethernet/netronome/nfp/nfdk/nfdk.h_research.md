# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfdk/nfdk.h

## Purpose
This header defines the NFDK datapath descriptor ABI and function declarations shared by the NFDK ring and datapath implementation files.

## Important APIs and Data Structures
- `struct nfp_nfdk_tx_desc` models an 8-byte TX descriptor with overlapping DMA, TSO, and metadata views.
- `struct nfp_nfdk_tx_buf` is the software-side companion slot used to remember SKBs, RX fragments, DMA addresses, or TSO packet counts.
- Descriptor constants define block size, max data per descriptor/head/block, gather limits, metadata flags, DMA length fields, descriptor types, and EOP.
- `nfp_nfdk_headlen_to_segs()` computes how many descriptors are needed for a packet head.
- Public declarations include `nfp_nfdk_tx()`, `nfp_nfdk_poll()`, `nfp_nfdk_ctrl_tx_one()`, `nfp_nfdk_ctrl_poll()`, and `nfp_nfdk_rx_ring_fill_freelist()`.

## Control Flow
This file has no runtime control flow beyond inline helpers. It encodes the assumptions that `dp.c` and `rings.c` use to decide ring capacity, block completion, descriptor construction, and completion walk lengths.

## Dependencies
It depends on Linux bit operations and fixed-width types. The optional `nfp_nfdk_ipsec_tx()` declaration depends on `CONFIG_NFP_NET_IPSEC`; otherwise a no-op inline preserves call-site simplicity.

## Integration Points
`dp.c` consumes all descriptor masks and software buffer encodings. `rings.c` uses the constants to size rings and expose NFDK support via `nfp_nfdk_ops`. `nfp_net_common.c` selects NFDK when firmware reports the NFDK datapath ABI.

## Risks
The descriptor layout is firmware ABI. Any incorrect mask, length limit, or union interpretation can corrupt DMA descriptors. The pointer tagging macros rely on alignment and must not leak tagged pointer values to hardware.

## Test and Build Signals
Useful signals are successful NFDK driver compile, packet TX/RX under linear, fragmented, GSO, XDP_TX, and IPsec cases, plus absence of descriptor overflow or ring corruption warnings.
