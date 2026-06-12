# Research: sources/linux/drivers/net/ethernet/cirrus/mac89x0.c

## Purpose
This file implements a Macintosh/NuBus-oriented CS89x0 Ethernet driver. It targets a CS8900-style controller exposed through the Macintosh slot E pseudo-ISA and shared-memory arrangement, reusing the CS89x0 register model while adapting accesses for NuBus byte order and slot addressing.

## Important APIs/data structures
`struct net_local` records message level, chip type/revision, chosen transmit command, receive mode, receive interrupt configuration, and transmit-underrun escalation state. The driver uses `mac89x0_netdev_ops` for open, stop, transmit, stats, RX mode, MAC address setting, and address validation. Register access is split between `readreg_io`/`writereg_io` for address/data I/O style access and `readreg`/`writereg` for shared-memory packet-page access; all accessors swab 16-bit values for the platform.

Probe and lifecycle functions are `mac89x0_device_probe`, `mac89x0_device_remove`, and the `platform_driver` registered by `module_platform_driver`. RX/TX/IRQ functions mirror the CS89x0 model: `net_open`, `net_send_packet`, `net_interrupt`, `net_rx`, `net_close`, `net_get_stats`, `set_multicast_list`, and `set_mac_address`.

## Control flow
Probe allocates an Ethernet device, assumes slot E, refuses to bind if a real NuBus card occupies that slot, constructs the pseudo-ISA I/O address and shared-memory address, checks for hardware register presence, validates the CS89x0 signature, enables shared memory, reads product ID and EEPROM MAC address, sets the IRQ from the slot, assigns netdev operations, and registers the netdev.

Open disables interrupts, requests the slot IRQ, programs the chip IRQ selector, writes the station MAC, enables RX/TX, programs RX/TX/Buf event masks, enables interrupts, and starts the queue. Transmit disables local IRQs, stops the queue, writes Tx command/length, verifies `READY_FOR_TX_NOW`, copies skb data into the shared-memory transmit frame window, and frees the skb. The interrupt handler drains ISQ events, calling `net_rx`, updating TX/error/collision counters, waking the queue, and escalating `send_cmd` after repeated TX underruns. Receive reads status/length from shared memory, allocates an skb, copies frame bytes from the shared-memory receive window, submits via `netif_rx`, and updates stats.

## Dependencies
This file depends on `cs89x0.h` for hardware constants, Linux netdevice/etherdevice/platform APIs, NuBus helpers and slot resource iteration, interrupt handling, and Macintosh-specific address/IRQ conventions. It does not depend on the ISA/platform probing code in `cs89x0.c` at runtime, but the two files share the same hardware definitions.

## Integration points
The driver integrates as a platform driver named `mac89x0`. It exposes standard netdev operations and statistics. It also depends on NuBus slot discovery to avoid conflicting with a real card in slot E and uses `SLOT2IRQ(slot)` for interrupt routing.

## Risks
The driver hard-codes slot E and magic pseudo-ISA/shared-memory offsets; changes may break the narrow hardware configuration it supports. The endian-swapped NuBus accessors are central to correctness. Transmit uses `local_irq_save` rather than a private spinlock, which fits this old single-device model but is delicate. The interrupt handler always returns `IRQ_HANDLED` after draining events and does not distinguish shared false positives. RX allocation uses `alloc_skb(length, GFP_ATOMIC)` without the alignment reserve used in `cs89x0.c`.

## Test/build signals
Build signals include successful compilation on configurations that provide NuBus and Macintosh platform support plus `cs89x0.h`. Runtime signals include probe logs for CS89x0 revision, MAC, IRQ, successful `register_netdev`, RX/TX packet counters, collision/missed counters, and absence of repeated underrun escalation or failed IRQ request.
