# Research: sources/linux/drivers/net/ethernet/dec/tulip/dmfe.c

## Purpose

This file implements the standalone PCI driver for Davicom DM910x/DM980x-compatible Ethernet controllers. It covers PCI probing, SROM and PHY access, descriptor-chain setup, interrupt-driven RX/TX, media and HomePNA handling, wake-on-LAN ethtool settings, timers, and suspend/resume.

## Important APIs and Data Structures

The main private state is `struct dmfe_board_info`, holding chip ID/revision, PCI/netdev pointers, MMIO base, CR register shadows, coherent descriptor and buffer pools, TX/RX descriptor pointers and counters, media/PHY state, HomePNA state, timer, statistics, WoL mode, and SROM bytes.

Hardware descriptors are `struct tx_desc` and `struct rx_desc`, both 32-byte aligned and chained through `tdes3`/`rdes3` plus software `next_*` pointers. Important entry points include `dmfe_init_one()`, `dmfe_remove_one()`, `dmfe_open()`, `dmfe_stop()`, `dmfe_start_xmit()`, `dmfe_interrupt()`, `dmfe_rx_packet()`, `dmfe_free_tx_pkt()`, `dmfe_timer()`, `dmfe_dynamic_reset()`, and module init/exit.

## Control Flow

Module init normalizes parameters such as debug, media mode, CR6 overrides, and HomePNA options, then registers the PCI driver. Probe skips certain SPARC on-board DM910x devices when the generic Tulip driver should own them, allocates a netdev, enables PCI I/O, requests regions, allocates coherent descriptor and TX buffer pools, maps BAR 0, reads 64 SROM words, sets the MAC from SROM offset 20, registers the netdev, and enables bus mastering.

Open requests IRQ, initializes CR shadows and mode-check state, calls `dmfe_init_dm910x()`, wakes the queue, and starts the periodic timer. Initialization resets the MAC, parses SROM/media, configures PHY/HomePNA, initializes descriptors, sends filter setup, enables CR6 TX/RX, and installs interrupt masks.

TX copies skb data into a preallocated TX buffer, fills descriptor length/control bits, either gives ownership to hardware immediately or queues it, polls TX, manages queue stop/wake, and frees the skb. Interrupts acknowledge CR5, mask CR7, handle bus errors, receive packets, refill RX buffers, free TX descriptors, perform mode-check transition, and restore CR7. The timer monitors media/link, HomePNA remote state, TX timeout, and deferred reset conditions.

## Dependencies

The driver uses PCI, DMA coherent and streaming APIs, MMIO I/O accessors, netdevice, ethtool, timers, CRC32, OF checks for SPARC handoff, and module parameters. It is built by `CONFIG_DM9102`.

## Integration Points

It registers a PCI driver named `dmfe` for Davicom IDs `0x9132`, `0x9102`, `0x9100`, and `0x9009`. Netdev integration is via `netdev_ops`; ethtool exposes WoL and driver info. PHY access is bit-banged through DCR9 except for DM9132 direct register access.

## Risks

The data path copies TX into a fixed coherent pool and uses custom ring counters, so descriptor accounting errors can stall the queue. RX buffers are streaming-mapped and must be unmapped/free correctly. Media mode detection is legacy and timer-driven. The driver has many module-parameter-controlled branches, HomePNA programming paths, and special SPARC/Tulip ownership handling.

## Test and Build Signals

Build with `CONFIG_DM9102` should produce `dmfe.o`. Runtime signals include PCI probe log with Davicom model, successful SROM MAC read, open IRQ success, RX/TX stats movement, timer-driven link mode updates, ethtool WoL state changes, suspend/resume reinitialization, and absence of repeated dynamic reset or CR5 bus error messages.
