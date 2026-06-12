# Research: sources/linux/drivers/net/ethernet/dec/tulip/tulip.h

## Purpose
`tulip.h` is the central contract for the DEC Tulip-family driver files. It defines chip identifiers, hardware register offsets and bits, descriptor formats, media-table structures, the per-device private state, function prototypes, and inline helpers for starting, stopping, and restarting Tx/Rx.

## Important APIs/Data Structures
`struct tulip_chip_table` maps a chip to I/O size, interrupt mask, feature flags, media timer, and media work callback. `enum chips` defines stable indices used throughout the driver and must remain ordered. `enum tbl_flag`, `enum MediaIs`, `enum status_bits`, `enum tulip_mode_bits`, bus config bits, CSR offsets, and Comet power-management bits provide common hardware constants.

`struct tulip_rx_desc` and `struct tulip_tx_desc` model the four-word DMA descriptors. `enum desc_status_bits` defines ownership, packet-boundary, ring-wrap, and receive error bits. `struct medialeaf`, `struct mediatable`, and `struct mediainfo` represent EEPROM-derived media configuration. `struct ring_info` tracks skb and DMA mapping pairs.

`struct tulip_private` is the main per-device state: descriptor rings and DMA addresses, skb buffers, setup frame, chip identity, NAPI/timers/work, multicast filters, locks, ring indices, media/autonegotiation flags, CSR shadow values, EEPROM, MII PHY addresses and advertisements, PCI device, MMIO base, WOL state, and current netdevice pointer.

## Control Flow
The header itself has no top-level runtime flow, but its inline helpers are active control points. `tulip_start_rxtx()` writes `tp->csr6 | RxTx` to CSR6 and performs an MMIO read flush. `tulip_stop_rxtx()` clears Tx/Rx enable bits, waits for CSR5 transmit and receive state fields to go idle, and logs if the stop times out. `tulip_restart_rxtx()` stops, delays briefly, and starts. `tulip_tx_timeout_complete()` restarts the MAC, writes CSR1 transmit demand, and increments `tx_errors`.

## Dependencies
The header depends on core Linux kernel networking, PCI, timers, spinlocks, ethtool, unaligned access helpers, I/O accessors, and architecture IRQ declarations. It declares cross-file interfaces for `21142.c`, `pnic.c`, `pnic2.c`, `eeprom.c`, `interrupt.c`, `media.c`, `timer.c`, and `tulip_core.c`.

## Integration Points
Every listed Tulip source includes or depends on this file except the standalone Xircom and ULi logic; `winbond-840.c` includes it for shared descriptor constants and Tulip-like definitions but undefines `PKT_BUF_SZ`. `tulip_core.c` owns the `tulip_tbl[]`, `medianame[]`, and `tulip_media_cap[]` definitions declared here. Media, timer, PNIC, interrupt, and EEPROM code communicate through `struct tulip_private`.

## Risks
The chip enum order is explicitly used as an array index, so reordering breaks `tulip_tbl[]` and PCI driver data. Many bit constants are hardware-specific magic values; using the wrong mask can change reserved CSR bits. Inline start/stop helpers perform real MMIO and delay loops, so callers must already have correct locking and netdevice lifetime. `struct tulip_private` is shared broadly, increasing coupling between media, interrupt, and core code.

## Test/Build Signals
Build signals include successful compilation of all Tulip objects against these prototypes and constants. Runtime signals from inline helpers appear as `tulip_stop_rxtx() failed` debug logs and transmit timeout counters. Structural tests should focus on ring sizes, descriptor wrap behavior, chip-table indexing, and lock-safe calls into the inline Rx/Tx restart helpers.
