# Research: sources/linux/drivers/net/ethernet/apple/macmace.c

## Purpose
Implements the platform MACE Ethernet driver for older Macintosh systems with onboard MACE and PSC DMA rather than macio DBDMA. It handles fixed hardware addresses, PROM MAC extraction, coherent DMA buffers, PSC command programming, packet TX/RX, interrupts, and platform-driver lifecycle.

## Important APIs/Data Structures
`struct mace_data` stores platform device, MACE register pointer, IRQ numbers, coherent TX/RX rings and DMA addresses, RX/TX slots, counters, and chip ID. `struct mace_frame` represents a received frame in the PSC DMA buffer with status/count metadata and payload. `mace_netdev_ops` includes open, close, start_xmit, tx_timeout, multicast, set_address, and validate_addr.

## Control Flow
`mace_probe` allocates a netdev, points at fixed `MACE_BASE` and `MACE_PROM`, reads a bit-reversed PROM MAC with checksum, sets netdev ops/watchdog, and registers the device. `mace_open` resets the chip, requests MAC and DMA IRQs, allocates coherent TX/RX rings, resets PSC DMA, enables RX/TX, and masks receive interrupts because DMA handles receive completion. TX copies SKB data into the coherent TX buffer, programs PSC write address/length/command, flips slots, and frees the SKB. Main MAC interrupts handle TX status and errors; DMA interrupts process PSC read/write completion, parse received frames through `mace_dma_rx_frame`, recycle ring halves, and wake TX capacity. Timeout resets TX/RX DMA and the MAC.

## Dependencies
Depends on m68k Macintosh hardware definitions: fixed MACE addresses, PSC DMA registers, platform IRQ constants, `mace.h`, bit-reversal helpers, coherent DMA APIs, and Linux netdev APIs.

## Integration Points
Registers as platform driver alias `platform:macmace`. Packet integration uses `eth_type_trans`, `netif_rx`, stats, and netdev queue control.

## Risks
The driver assumes fixed MMIO addresses and PSC behavior. Close disables DMA but resource freeing occurs in remove, so open/close lifetime and remove ordering matter. TX uses a single-buffer style queue with manual `tx_count`; lost DMA completions can stop the queue until watchdog recovery.

## Test/Build Signals
Build requires the classic Macintosh platform configuration. Runtime signals include valid PROM checksum, successful IRQ and DMA allocation, PSC DMA interrupts, packet counters, TX queue wakeups, and no recurring timeout or invalid XMTFS messages.
