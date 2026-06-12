# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_eth_io_defs.h

## Purpose
`ena_eth_io_defs.h` describes the ENA ethernet IO descriptor ABI shared between the Linux driver and ENA hardware/firmware. It contains protocol indexes, TX/RX descriptor layouts, completion layouts, interrupt moderation registers, NUMA hint registers, and bit masks for all fields.

## Important APIs/data structures
The key TX structures are `struct ena_eth_io_tx_desc`, `struct ena_eth_io_tx_meta_desc`, and `struct ena_eth_io_tx_cdesc`. They encode buffer lengths, request id bits, phase/first/last/completion flags, checksum and TSO metadata, DMA addresses, header lengths, MSS, and completion status.

The key RX structures are `struct ena_eth_io_rx_desc`, `struct ena_eth_io_rx_cdesc_base`, and `struct ena_eth_io_rx_cdesc_ext`. They encode buffer addresses, ownership/control flags, request ids, packet lengths, protocol parse status, checksum status, fragment status, RSS hash, queue id, and device packet offset.

`struct ena_eth_io_intr_reg` and `struct ena_eth_io_numa_node_cfg_reg` define MMIO values used for interrupt unmask/moderation and NUMA/TPH configuration.

## Control flow
This file has no executable control flow. Its field layouts are consumed by queue-building code in the ENA communication layer and by inline helpers in `ena_eth_com.h`. TX code writes descriptor fields according to `ena_com_tx_ctx`; RX code posts `ena_eth_io_rx_desc` buffers and later parses completion descriptors into `ena_com_rx_ctx`.

## Dependencies
The definitions rely on kernel bit helpers such as `BIT()` and `GENMASK()`. They are tightly coupled to the ENA hardware ABI and to higher-level enums and admin feature negotiation in the ENA communication layer.

## Integration points
`ena_eth_com.h` references `struct ena_eth_io_tx_desc`, `struct ena_eth_io_tx_cdesc`, `struct ena_eth_io_intr_reg`, and `struct ena_eth_io_numa_node_cfg_reg`. `ena_netdev.c` consumes protocol indexes for checksum decisions. TX checksum/TSO setup in `ena_netdev.c` maps skb protocol state into the L3/L4 enum values defined here.

## Risks
Any layout, mask, or shift change is an ABI change with hardware-visible consequences. The descriptor comments include reserved MBZ/MBO requirements; violating them can cause malformed descriptors or device resets. Request id fields are split across words, so mask/shift mistakes can corrupt completion matching. RX checksum bits are only valid under specific protocol/fragment conditions, and misinterpreting them can incorrectly mark bad packets as checksum verified.

## Test/build signals
Compile-time signal is successful ENA driver build with no descriptor type or mask errors. Runtime validation comes from stable TX/RX under checksum offload, TSO, RSS hash reporting, RX fragmented packet handling, LLQ and non-LLQ TX modes, interrupt moderation, and no malformed descriptor reset reasons.
