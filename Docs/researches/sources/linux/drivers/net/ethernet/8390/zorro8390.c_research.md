# Research: sources/linux/drivers/net/ethernet/8390/zorro8390.c

## Purpose
This file implements the Amiga Zorro-II NS8390 Ethernet driver for Ariadne II and X-Surf cards. It adapts the generic 8390 core included from `lib8390.c` to Zorro memory-mapped register access, Zorro device matching, Amiga shared port IRQs, and board-specific I/O offsets.

## Important APIs/Data Structures
- `cards[]` maps Zorro product IDs to card names and register offsets.
- `zorro8390_zorro_tbl` and `struct zorro_driver zorro8390_driver` expose the device table, probe, and remove hooks to the Zorro bus.
- `zorro8390_netdev_ops` wires Linux netdev operations to generic `__ei_*` 8390 helpers plus local open/close wrappers.
- Local 8390 callbacks `zorro8390_reset_8390`, `zorro8390_get_8390_hdr`, `zorro8390_block_input`, and `zorro8390_block_output` implement reset and remote-DMA data movement for `ei_status`.
- `zorro8390_offsets` describes the 16 register spacing used by these boards.

## Control Flow
Module init registers a Zorro driver. Probe (`zorro8390_init_one`) identifies the matched card, allocates an 8390 netdev with `____alloc_ei_netdev`, reserves the memory window, translates it with `ZTWO_VADDR`, and calls `zorro8390_init`. Initialization resets the RTL8019/8390, programs enough registers to read the station address PROM, switches to word mode, requests `IRQ_AMIGA_PORTS`, fills `ei_status`, initializes the generic 8390 core with `__NS8390_init`, and registers the netdev. Runtime transmit, receive, stats, multicast, tx timeout, and optional poll-controller paths are delegated to `lib8390.c` through the netdev ops. Remove unregisters the netdev, frees the shared IRQ, releases the memory region, and frees the device.

## Dependencies
The driver depends on Linux netdevice/etherdevice APIs, the Zorro bus, Amiga interrupt and hardware helpers, and the generic 8390 implementation included directly as `lib8390.c`. It uses Zorro-specific byte/word accessors (`z_readb`, `z_writeb`, `z_readw`, `z_writew`) and Amiga constants such as `IRQ_AMIGA_PORTS` and `ZTWO_PADDR`.

## Integration Points
The main integration point is the generic NS8390 core through `ei_status` callbacks and `zorro8390_netdev_ops`. Hardware discovery integrates through Zorro product IDs. Build integration is indirect through the 8390 vendor subtree Kconfig/Makefile outside this work item. Network stack integration occurs at `register_netdev`, while interrupt integration uses the shared Amiga ports IRQ and generic `__ei_interrupt`.

## Risks
The file includes `lib8390.c` directly and relies on global-ish `ei_status` macros from that core, so callback setup order is important. Remote-DMA routines detect but cannot recover cleanly from unexpected concurrent DMA state beyond logging and returning. Reset and transmit remote-DMA completion use short jiffies timeouts; slow or wedged hardware can trigger reset/reinit paths. The remove path assumes successful probe state for IRQ and memory release. The card PROM read and word-swapping logic are board-specific and fragile if new Zorro 8390 variants are added.

## Test/Build Signals
Build signals include successful compilation of the 8390 Zorro driver with Zorro, Amiga, and lib8390 symbols available. Runtime signals are probe logs with card name, board address, and MAC address; successful `register_netdev`; open/close through `__ei_open` and `__ei_close`; and clean packet movement through the generic 8390 interrupt path. Negative signals include reset-ack warnings, remote-DMA conflict logs, transmit RDC timeout warnings, or memory-region/IRQ request failures.
