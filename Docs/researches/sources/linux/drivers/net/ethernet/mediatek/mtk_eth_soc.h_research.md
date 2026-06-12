# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_eth_soc.h

## Purpose

`mtk_eth_soc.h` is the shared private interface for the MediaTek SoC Ethernet driver. It centralizes register offsets, descriptor layouts, SoC capability flags, ring structures, per-MAC/per-Ethernet state, and helper APIs used by the PPE, tc offload, WED, DMA, MAC, and path setup code.

## Important APIs/Data Structures

- Register and bit definitions cover FE/PSE/GDMA/CDMA/PDMA/QDMA, LRO, DMA descriptor fields, MAC control/status, XMAC, MDIO, and IRQ grouping.
- `struct mtk_rx_dma`, `struct mtk_rx_dma_v2`, `struct mtk_tx_dma`, and `struct mtk_tx_dma_v2` describe hardware descriptor formats for older and newer NETSYS generations.
- `struct mtk_tx_ring` and `struct mtk_rx_ring` track descriptor memory, DMA addresses, producer/consumer indexes, page-pool/XDP state, and ring sizes.
- `struct mtk_soc_data` captures SoC-specific register maps, capabilities, descriptor sizing, FOE sizing, PPE count, offload version, hash offset, DMA limits, and accounting support.
- `struct mtk_eth` is the top-level device state: MMIO/regmaps, netdevs, MACs, IRQs, DMA rings, NAPI contexts, clocks, PPE instances, flow table, XDP program, and reset monitor state.
- `struct mtk_mac` binds one netdev/MAC to phylink, statistics, HWLRO addresses, PPE index, and device notifier state.
- Inline helpers such as `mtk_is_netsys_v2_or_greater()`, `mtk_foe_get_entry()`, `mtk_get_ib1_pkt_type()`, and VLAN/PPPoE mask helpers abstract NETSYS version differences in FOE bit layouts.

## Control Flow

This header has no executable driver path by itself, but it defines the contract that implementation files follow. Probe code fills `struct mtk_eth` and `struct mtk_mac` using `struct mtk_soc_data`; DMA setup uses ring and descriptor structures; packet TX/RX paths interpret descriptor macros; PPE and offload paths use the FOE helper inlines; WED setup reaches into `mtk_eth` for the Ethernet device, PPE, and DMA-device switching.

## Dependencies

The header depends on Linux networking, DMA, phylink, rhashtable, DIM, page-pool, and BPF trace headers. It includes `mtk_ppe.h`, creating a direct dependency from the main Ethernet state to PPE flow/offload structures. Several prototypes reference types from tc/flow offload through included kernel networking headers.

## Integration Points

- `mtk_ppe.c`, `mtk_ppe_offload.c`, and `mtk_ppe_debugfs.c` consume FOE helpers, PPE pointers, SoC version checks, PSE port definitions, and the global flow table.
- `mtk_wed.c` uses `struct mtk_eth`, SoC version/capability data, PPE callbacks, DMA-device switching, and PSE/descriptor definitions.
- Core MediaTek Ethernet sources outside this work item provide implementations for `mtk_w32()`, `mtk_r32()`, `mtk_m32()`, path setup, stats update, and DMA-device selection.
- Kconfig/Makefile integration builds this header into `mtk_eth.o` users when `CONFIG_NET_MEDIATEK_SOC` is enabled.

## Risks

- Bitfield helpers must match each NETSYS generation; incorrect masks can silently corrupt FOE, VLAN, queue, or WDMA metadata.
- `mtk_foe_get_entry()` performs byte arithmetic on `ppe->foe_table` using `soc->foe_entry_size`, so incorrect sizing or SoC data breaks table indexing.
- Many register macros encode generation-specific offsets or special GMAC3 cases; misuse can target the wrong hardware block.
- Because the header includes PPE definitions, changes can create broad rebuild and coupling effects across DMA, tc offload, and WED paths.

## Test/Build Signals

- The relevant build target is `CONFIG_NET_MEDIATEK_SOC`, which links `mtk_eth_soc.o`, `mtk_eth_path.o`, `mtk_ppe.o`, `mtk_ppe_debugfs.o`, and `mtk_ppe_offload.o` into `mtk_eth.o`.
- `CONFIG_NET_MEDIATEK_SOC_WED` adds WED users of this header.
- Compile coverage should include at least NETSYS v1/v2/v3 SoC data because several inline helpers branch on `eth->soc->version`.
- Runtime signals include successful probe, DMA ring setup, phylink operation, tc offload programming, and absence of descriptor/PPE register warnings.
