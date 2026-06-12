# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_netdev.h

## Purpose
`ena_netdev.h` is the central ENA Linux driver header. It defines driver constants, queue indexing macros, adapter/ring/private structures, statistics structures, reset flags, and cross-module function prototypes shared by netdev, ethtool, XDP, and PHC code.

## Important APIs/data structures
Important constants include driver version/name, BAR indexes, default/minimum ring sizes, queue index conversion macros, MSI-X vector layout, RX refill thresholds, MTU/page-size constraints, packet buffer limits, RSS table size, and watchdog thresholds.

`struct ena_irq` stores interrupt handler metadata and affinity. `struct ena_napi` couples NAPI with TX/RX rings and DIM state. `struct ena_tx_buffer` and `struct ena_rx_buffer` track per-request skb/XDP/page/DMA buffer state. `struct ena_ring` represents one TX or RX queue and includes free ids, buffer arrays, ENA IO SQ/CQ handles, XDP state, stats, NUMA data, ring indexes, and queue configuration. `struct ena_adapter` is the device-wide private state for PCI, netdev, queues, interrupts, timers, reset, stats, XDP, PHC, devlink, and debugfs.

## Control flow
This header has no standalone execution, but it defines the state transitions used by implementation files. `ena_reset_device()` records a reset reason, applies a memory barrier, and sets the trigger-reset flag. `ena_increase_stat()` wraps u64 stat updates. `ena_ring_tx_doorbell()` writes the SQ doorbell and increments doorbell stats.

## Dependencies
The header depends on Linux network, interrupt, DIM, BPF/XDP, VLAN, devlink, and skb APIs. It includes `ena_com.h` and `ena_eth_com.h`, so it inherits ENA admin/IO queue and descriptor context definitions.

## Integration points
`ena_netdev.c` owns most structure initialization and lifecycle transitions. `ena_ethtool.c` reads stats, ring sizes, queue counts, and PHC/devlink-adjacent values through these structures. `ena_xdp.c` uses ring and adapter XDP fields and calls common TX/resource helpers declared here. `ena_phc.c` stores `struct ena_phc_info *` in the adapter and uses the adapter's ENA device and netdev.

## Risks
This header defines cross-file contracts; changing fields or queue-index macros can break TX/RX queue pairing, XDP queue partitioning, stats reporting, or MSI-X vector mapping. Several fields are read concurrently by NAPI, timer, reset, and ethtool paths, so updates must preserve locking, barriers, and `u64_stats_sync` usage. `ENA_PAGE_SIZE` intentionally caps large-page systems to 16 KiB for ENA buffer length limits; altering it affects RX buffer layout and XDP maximum MTU.

## Test/build signals
Build coverage is broad because all ENA modules include this header. Runtime signals include correct queue counts, matching ethtool stats, stable XDP queue allocation, valid reset reasons, working interrupt affinity/NAPI, and no struct layout assumptions broken by cross-file users.
