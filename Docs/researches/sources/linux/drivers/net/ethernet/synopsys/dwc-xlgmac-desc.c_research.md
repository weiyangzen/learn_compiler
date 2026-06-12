# Research: sources/linux/drivers/net/ethernet/synopsys/dwc-xlgmac-desc.c

## Purpose
This file owns XLGMAC channel/ring allocation, descriptor metadata initialization, RX page-buffer allocation, TX SKB DMA mapping, and descriptor cleanup.

## Important APIs/Data Structures
It fills `struct xlgmac_desc_ops` through `xlgmac_init_desc_ops()`. Important internals are `xlgmac_alloc_channels_and_rings()`, `xlgmac_free_channels_and_rings()`, `xlgmac_map_tx_skb()`, `xlgmac_map_rx_buffer()`, `xlgmac_unmap_desc_data()`, `xlgmac_tx_desc_init()`, and `xlgmac_rx_desc_init()`. It works with `struct xlgmac_channel`, `struct xlgmac_ring`, `struct xlgmac_desc_data`, and page allocation descriptors.

## Control Flow
Open calls the descriptor ops to allocate channels, TX/RX rings, coherent DMA descriptor arrays, and per-descriptor metadata. RX initialization maps header and payload page slices for each descriptor, then calls hardware descriptor reset/init ops. TX mapping reserves optional context descriptors for TSO/VLAN changes, maps header/data/frags into descriptor data entries, stores the SKB on the final entry, and records descriptor count. Cleanup unmaps DMA mappings, frees SKBs, drops page references, and clears saved partial RX state.

## Dependencies
It depends on coherent DMA allocation, streaming DMA APIs, SKB fragment mapping, page allocation, ring macros from `dwc-xlgmac.h`, and hardware ops from `dwc-xlgmac-hw.c`.

## Integration Points
`dwc-xlgmac-net.c` calls descriptor ops during open/close, xmit, RX refresh, and data cleanup. Hardware init calls descriptor init ops before enabling DMA.

## Risks
`xlgmac_init_ring()` leaks the coherent descriptor block if metadata allocation fails before higher-level cleanup sees a fully initialized ring. Error labels in `xlgmac_alloc_channels()` free incremented ring pointers rather than original bases after assignment changes, which is fragile. DMA mapping failure during TX must unwind all descriptors already mapped.

## Test/Build Signals
Runtime validation should include open/close loops, TX with linear and fragmented SKBs, TSO, VLAN-tagged TX, RX under memory pressure, and DMA debug checks for unmap balance.
