# Research: sources/linux/drivers/net/ethernet/dec/tulip/tulip_core.c

## Purpose
`tulip_core.c` is the main PCI network driver for DEC 21x4x Tulip-family Ethernet chips and several compatible devices. It owns module parameters, PCI IDs, chip capability tables, probe/remove, open/close, ring initialization, transmit path, multicast filtering, MII ioctl handling, WOL, and power management.

## Important APIs/Data Structures
The main exported/shared definitions are `medianame[]`, `tulip_media_cap[]`, `tulip_tbl[]`, and `tulip_debug`. The netdevice operations are `tulip_open`, `tulip_close`, `tulip_start_xmit`, `tulip_tx_timeout`, `tulip_get_stats`, `private_ioctl`, and `set_rx_mode`.

`struct tulip_private` from `tulip.h` holds rings, timers, locks, media state, EEPROM, WOL, and PCI/MMIO state. The PCI ID table maps many vendor/device IDs to `enum chips` values. The chip table maps each chip to feature flags, interrupt masks, and media callbacks.

## Control Flow
Module init copies module parameters into shared interrupt/Rx settings and registers the PCI driver. Probe filters unsupported boards, applies chipset/chip quirks, enables PCI, allocates netdev and coherent descriptor rings, maps BAR `TULIP_BAR`, initializes locks/timers/work, reads EEPROM or MAC registers, derives a MAC address, applies module media options, parses EEPROM media tables, scans MII when required, registers the netdevice, chooses the link-change hook, initializes transceiver registers, and leaves the device in snooze.

Open initializes rings, requests IRQ, calls `tulip_up()`, and starts the queue. `tulip_up()` wakes the chip, resets it, programs ring DMA addresses, sets MAC/filter setup, selects initial media, configures chip-specific media/autonegotiation, enables interrupts, starts Rx/Tx, issues Rx poll demand, and arms the media timer.

Transmit maps skb data, fills the next Tx descriptor, sets ownership last, advances `cur_tx`, and writes CSR1 transmit demand. Close stops the queue, calls `tulip_down()`, frees IRQ, and releases rings. Timeout handling either schedules media-work recovery or restarts the MAC directly. Suspend/resume call the same down/up pieces with WOL handling.

## Dependencies
This file depends on Linux PCI, netdevice, etherdevice, DMA mapping, MII, CRC32, ethtool, unaligned access, and optional SPARC/OF support. It depends heavily on `tulip.h` plus helpers implemented in `media.c`, `timer.c`, `pnic.c`, `pnic2.c`, EEPROM code, and interrupt code.

## Integration Points
The chip table connects core probe/open paths to per-chip media timers and work callbacks. `private_ioctl()` exposes MII and internal NWay registers to userspace ioctl callers. `set_rx_mode()` integrates multicast updates either through hardware hash registers or queued Tulip setup frames. Power management integrates Comet WOL registers with ethtool WOL settings and PCI wake control.

## Risks
This file coordinates DMA descriptors, interrupts, timers, workqueues, and PCI lifetime, so ordering is critical. Descriptor ownership must be written last and memory barriers are relied on. Setup-frame queuing shares Tx ring capacity with real packets. EEPROM handling includes many board-specific fixups and fake MAC fallback. Chip quirks alter CSR0 and media setup in ways that can regress old hardware. Suspend frees IRQ after `tulip_down()` and resume re-requests it, creating error paths.

## Test/Build Signals
Build signals include `module_init(tulip_init)`, `module_exit(tulip_cleanup)`, PCI device table registration, and references to optional config blocks such as `CONFIG_TULIP_DM910X`, `CONFIG_TULIP_NAPI`, `CONFIG_TULIP_MMIO`, and `CONFIG_TULIP_MWI`. Runtime validation signals include probe logs, selected media logs, timeout warnings, WOL support logs, carrier changes from media code, descriptor stats, and successful ifup/ifdown, suspend/resume, MII ioctl, multicast, and Tx timeout recovery.
