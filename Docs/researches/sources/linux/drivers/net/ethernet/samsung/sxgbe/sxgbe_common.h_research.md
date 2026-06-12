# Research: sources/linux/drivers/net/ethernet/samsung/sxgbe/sxgbe_common.h

## Purpose
`sxgbe_common.h` is the central shared header for the Samsung SXGBE driver. It defines driver constants, feature limits, statistics, hardware operation tables, queue state, hardware capability fields, private driver state, and cross-file prototypes.

## Important APIs/Data Structures
- Constants describe resource names, driver versions, queue limits, DMA coalescing bounds, FIFO sizes, flow-control modes, RX error/type codes, EEE/LPI flags, MAC filter bits, MTU bounds, register dump ranges, and queue iteration.
- `enum dma_irq_status` defines bit flags returned by DMA interrupt status handlers, such as `handle_tx`, `handle_rx`, `tx_hard_error`, and `rx_hard_error`.
- `struct sxgbe_extra_stats` contains software counters for IRQs, bus errors, EEE/LPI, RX errors, packet types, filters, and PTP/context events.
- `struct sxgbe_core_ops`, `struct sxgbe_ops`, and forward declarations bind MAC core, descriptor, DMA, and MTL operation tables.
- `struct sxgbe_tx_queue` and `struct sxgbe_rx_queue` hold DMA descriptor rings, skb arrays, DMA addresses, ring cursors, IRQ numbers, coalescing, and queue IDs.
- `struct sxgbe_hw_features` records probed hardware capabilities across three feature words.
- `struct sxgbe_priv_data` is the primary per-netdev driver state, including queues, DMA sizes, MMIO base, netdev/device pointers, ops, PHY/MDIO state, flow control, statistics, clock, PTP, traffic classes, and EEE state.

## Control Flow
The header itself has no executable control flow. It defines the structures and function pointers that the main SXGBE driver uses to initialize hardware, allocate rings, service interrupts, expose ethtool, manage PHY/MDIO, suspend/resume, and enable EEE.

## Dependencies
It relies on kernel networking, PHY, MII, clock, PTP, and platform data types through the including translation units. It references `sxgbe_desc_ops`, `sxgbe_dma_ops`, and `sxgbe_mtl_ops`, which are supplied by sibling headers/source files.

## Integration Points
Every SXGBE implementation file in this subset includes this header. `sxgbe_core.c`, `sxgbe_dma.c`, and `sxgbe_desc.c` provide operation tables declared here or by sibling headers; `sxgbe_ethtool.c` reads `sxgbe_priv_data`, `sxgbe_extra_stats`, hardware capabilities, DMA ops, clock, and PHY state. Main/platform code outside this work item consumes the prototypes and private state.

## Risks
The large shared private structure makes cross-file coupling high; field layout changes can silently affect ethtool stat offsets and queue logic. `SXGBE_TX_QUEUES` is 8 while `SXGBE_MAX_TX_CHANNELS` is 16, so callers must distinguish configured queues from advertised maxima. Several constants encode hardware register semantics and must match `sxgbe_reg.h` and descriptor bitfields. Typographical stat names, such as `dvan_ocvlan_icvlan_pkt`, become ABI-visible ethtool strings.

## Test/Build Signals
Compilation across all SXGBE objects is the main build signal for this header. Runtime signals include correct queue counts, ethtool stats size/strings, DMA IRQ return bits, EEE behavior, MTU bounds, hardware feature parsing, and absence of offset mismatches in `sxgbe_get_ethtool_stats()`.
