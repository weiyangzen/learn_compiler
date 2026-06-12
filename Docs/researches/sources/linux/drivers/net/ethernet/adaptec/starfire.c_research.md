# Research: sources/linux/drivers/net/ethernet/adaptec/starfire.c

## Purpose
This file implements the PCI driver for Adaptec Starfire/DuraLAN Ethernet adapters. It handles PCI resource setup, MMIO register programming, firmware-assisted operation, descriptor and completion queues, NAPI receive processing, TX completion in interrupt context, MII link management, VLAN filtering, checksum/scatter-gather support, ethtool operations, and PCI suspend/resume/remove.

## Important APIs/Data Structures
- `starfire_pci_tbl` matches PCI vendor/device IDs.
- `netdrv_tbl` describes supported chip variants and capability flags.
- Register-offset and bit enums describe the device MMIO programming model.
- Descriptor structures include `starfire_rx_desc`, `csum_rx_done_desc`/`full_rx_done_desc`, `starfire_tx_desc_1`/`starfire_tx_desc_2`, and `tx_done_desc`.
- `struct netdev_private` holds PCI/MMIO state, rings, completion queues, skb mapping arrays, MII state, NAPI state, interrupt timer configuration, VLAN bitmap, and queue indices.
- Module parameters tune debug level, MTU, interrupt work, interrupt latency, small-frame bypass, rx-copybreak, and hardware checksum.

## Control Flow
Module init registers a PCI driver after checking DMA address-size assumptions. Probe enables the PCI device, validates memory BARs, allocates a netdev, requests regions, maps MMIO, enables bus mastering/MWI, sets feature flags, reads the MAC address from EEPROM-visible registers, resets the chip, initializes `netdev_private` and MII helpers, configures netdev ops/ethtool/NAPI, registers the netdev, and probes PHYs. Open requests the IRQ, stops/resets the chip, allocates coherent queue memory if needed, initializes rings, loads RX/TX firmware files, programs RX/TX descriptor queues and completion queues, enables interrupts and DMA engines, starts NAPI, and starts the queue. TX maps skb linear data and fragments into descriptors, updates producer indices, and stops the queue when near full. IRQ handling clears interrupt causes, schedules NAPI for RX, drains the TX completion queue, updates stats, handles media changes and abnormal errors, and wakes the queue when space returns. NAPI polls RX completions through `__netdev_rx`, refills RX buffers, completes polling, and re-enables RX interrupts. Close disables interrupts and DMA, frees IRQ, unmaps/free skbs, and leaves coherent queue memory for later free at remove.

## Dependencies
The driver depends on PCI, DMA mapping/coherent APIs, request_firmware for `adaptec/starfire_rx.bin` and `adaptec/starfire_tx.bin`, NAPI, netdevice/etherdevice APIs, MII helpers, ethtool, VLAN APIs when enabled, CRC helpers for multicast filtering, and endian conversion for descriptors.

## Integration Points
Build integration comes from `CONFIG_ADAPTEC_STARFIRE`. Runtime integration includes PCI driver registration, firmware loader paths, netdev registration, MII ioctl/ethtool operations, VLAN add/kill callbacks, NAPI, and PCI PM callbacks. Hardware integration is through MMIO BAR 0 and PCI bus-master DMA.

## Risks
The driver has firmware dependencies; open can fail if firmware files are unavailable. It contains compile-time variants for descriptor type, zero-copy, VLAN, and 32/64-bit DMA, so assumptions about address size are guarded but still delicate. TX mapping error unwinding depends on accurate `used_slots` and fragment accounting. Interrupt work is bounded by `max_interrupt_work`; heavy interrupt storms can defer work. Some paths use older global `dev->stats` accounting and shared module parameters across all devices. The close path frees skbs but leaves coherent queue memory until remove, so reopen behavior depends on ring reinitialization. Link handling assumes at most one onboard PHY even though arrays allow two.

## Test/Build Signals
Build signals include successful compilation with PCI, MII, CRC32, firmware declarations, and the selected descriptor mode. Runtime probe signals are MAC/IRQ logs, successful PHY discovery, and the message reporting checksum/scatter-gather state. Open signals include firmware load success, IRQ request success, and active NAPI polling. Traffic tests should cover SG/checksum TX, RX copybreak and refill, VLAN filter programming, multicast modes, link changes, suspend/resume, and remove cleanup.
