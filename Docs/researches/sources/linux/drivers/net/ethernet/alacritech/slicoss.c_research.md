# Research: sources/linux/drivers/net/ethernet/alacritech/slicoss.c

## Purpose
`slicoss.c` implements a non-accelerated Linux netdev driver for Alacritech SLIC Gigabit Ethernet PCI adapters. It supports Mojave and Oasis cards, loads device firmware, reads EEPROM MAC data, manages RX/TX/status queues, handles interrupts through NAPI, reports ethtool stats, and registers as a PCI driver.

## Important APIs and Data Structures
The driver registers `slic_driver` with PCI IDs for Mojave and Oasis devices. `slic_netdev_ops` provides open, stop, transmit, set MAC, get stats, set RX mode, and address validation. `slic_ethtool_ops` provides driver info, link state, stat strings, and stat values.

Runtime state is `struct slic_device` from `slic.h`. UPR handling uses `struct slic_upr` and `struct slic_upr_list` to serialize asynchronous card requests for link status and configuration/EEPROM data. TX, RX, and status rings use model-defined descriptor structures and DMA mappings.

Firmware paths use `slic_load_firmware()` for main microcode and `slic_load_rcvseq_firmware()` for receive sequencer microcode. EEPROM paths use `slic_read_eeprom()`, `slic_eeprom_valid()`, and model-specific EEPROM structures.

## Control Flow
Probe enables the PCI device, configures bus mastering and PCI error reporting, sets a 32-bit DMA mask, requests BAR regions, allocates an Ethernet netdev, maps registers, initializes the card enough to load firmware and read EEPROM, adds NAPI, and registers the netdev.

Open turns carrier off, calls `slic_init_iface()`, starts the queue, and returns. Interface init allocates shared memory, loads firmware, loads receive sequencer firmware, initializes RX/TX/status queues, programs the shared ISR pointer, enables NAPI, configures interrupt aggregation, writes MAC address, initializes link state, starts PHY autonegotiation, requests the IRQ, enables interrupts, and queues an initial link-status UPR.

Interrupt flow masks card interrupts, checks the DMA-shared ISR value, schedules NAPI when work is present, and handles spurious interrupts by clearing status. NAPI reads ISR bits, handles errors, link events, UPR completion, receive packets, and TX command completions, then reenables interrupts when the budget is not exhausted.

Transmit flow maps the skb head, fills a TX descriptor, advances the put index, writes CBAR to notify hardware, and stops the queue when descriptors run low. TX completion drains status descriptors, unmaps DMA, frees skbs, updates stats, and wakes the queue when enough descriptors are free.

Receive flow refills aligned RX buffers through HBAR, checks descriptor status, unmaps completed buffers, skips the hardware RX header, records detailed error stats for Mojave/Oasis formats, or passes good packets to GRO with checksum marked unnecessary.

Close stops the queue and NAPI, disables interrupts, powers down RX/TX/PHY, clears pending UPRs, quiesces and resets the card, frees queues/shared memory, frees IRQ, and turns carrier off.

## Dependencies
The driver depends on PCI, netdevice, etherdevice, firmware loading, DMA mapping/pools, interrupts, NAPI, MII constants, CRC32 multicast hashing, ethtool, lists, delays, and u64 stats synchronization.

## Integration Points
Kconfig/Makefile build it as `slicoss`. Firmware files under `slicoss/` must be available to the kernel firmware loader. The networking stack integrates through netdev ops, ethtool ops, NAPI, and standard rtnl stats. PCI hotplug/remove integration unregisters and frees the netdev and BAR mapping.

## Risks
The driver relies on firmware during both probe-time EEPROM reading and open-time interface setup; missing or malformed firmware prevents operation. Queue indices depend on power-of-two lengths. RX buffer alignment is manually adjusted to 256 bytes and must remain consistent with DMA unmap addresses. The interrupt path uses DMA-shared ISR memory plus barriers; incorrect ordering could lose interrupts. TX only maps `skb_headlen`, so fragmented skbs would need validation by upper layers or feature constraints.

## Test and Build Signals
Build signals include `CONFIG_SLICOSS` module or built-in compilation and `MODULE_FIRMWARE` declarations. Runtime signals include successful PCI probe, firmware load, valid EEPROM checksum, registered netdev with MAC address, link UPR completion, TX/RX packet counters increasing, ethtool stats readable, no "no skb found" warnings, and clean remove after interface close.
