# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl8180/dev.c

## Purpose
This file is the core PCI/mac80211 driver for Realtek RTL8180, RTL8185, and RTL8187SE wireless devices. It handles PCI probe/remove, hardware detection, EEPROM parsing, DMA rings, interrupts, TX/RX, PHY access, MAC configuration, basic rates, beacon scheduling, filters, and mac80211 operation registration.

## Important APIs/Data Structures
- PCI device table `rtl8180_table` and `module_pci_driver(rtl8180_driver)`.
- mac80211 data: `rtl818x_rates`, `rtl818x_channels`, `rtl8180_ops`, supported band setup, and interface modes.
- Queue maps: `rtl8187se_queues_map` and `rtl8180_queues_map`.
- Core callbacks: `rtl8180_tx()`, `rtl8180_start()`, `rtl8180_stop()`, `rtl8180_add_interface()`, `rtl8180_config()`, `rtl8180_bss_info_changed()`, `rtl8180_conf_tx()`, and `rtl8180_configure_filter()`.
- Hardware helpers: `rtl8180_write_phy()`, `rtl8180_set_anaparam()`, `rtl8180_set_anaparam2()`, interrupt enable/disable, ring allocation/free, and EEPROM callbacks.

## Control Flow
Probe enables the PCI device, requests regions, maps MMIO or PIO, allocates `ieee80211_hw`, detects chip family from `TX_CONF`, reads EEPROM, selects an RF frontend, validates or randomizes the MAC address, and registers with mac80211. Starting the device allocates RX and TX rings, initializes hardware registers, requests the family-specific IRQ handler, enables interrupts, programs RX/TX configuration, and turns on TX/RX.

TX maps the skb for DMA, fills a descriptor, handles sequence assignment and RTS/CTS metadata, queues the skb, stops mac80211 queues near ring exhaustion, and kicks the correct hardware queue. Interrupt handlers acknowledge status, dispatch TX completions by queue, and drain RX descriptors. RX replaces each consumed skb with a new DMA buffer, computes signal format by chip family/RF, fills `ieee80211_rx_status`, and submits frames to mac80211. Stop disables interrupts and TX/RX, stops the RF frontend, frees IRQs and rings, and powers down analog state.

## Dependencies
This file depends on PCI, DMA mapping, interrupt, delay, EEPROM 93cx6, ethernet helpers, and mac80211. It includes `rtl8180.h`, RF frontend headers (`rtl8225.h`, `sa2400.h`, `max2820.h`, `grf5101.h`, `rtl8225se.h`), and the shared `rtl818x.h` CSR layout.

## Integration Points
- mac80211 calls the `ieee80211_ops` table for device lifecycle, TX, configuration, BSS changes, multicast/filter setup, queue parameters, and TSF reads.
- RF frontend modules provide `priv->rf` with `init`, `stop`, `set_chan`, and optional `calc_rssi`.
- Kbuild links this file into `rtl818x_pci.o` with all RF modules.
- EEPROM data feeds RF selection, MAC address, channel power, analog parameters, antenna diversity, and RTL8187SE calibration fields.

## Risks
- DMA descriptors require ordering barriers before ownership bits and polling register writes; mistakes can cause corrupt DMA.
- RX/TX ring allocation error paths must free partially initialized buffers and descriptors.
- RTL8187SE has separate descriptor formats, queue maps, interrupt status width, and register semantics.
- Beaconing is implemented with delayed work and regular TX queue use rather than full hardware beacon support.
- Several hardware constants and comments mark uncertain behavior, so regression testing needs actual devices.

## Test/Build Signals
- Build with `CONFIG_RTL8180` and dependencies `MAC80211`, `PCI`, and `EEPROM_93CX6`.
- Runtime signals include PCI probe log with chip/RF name, successful `ieee80211_register_hw()`, interrupt activity, scan/association, TX ACK reporting, RX signal reporting, channel changes, and clean stop/remove.
- Stress signals include ring-full queue stop/wake behavior, DMA mapping failures, suspend/resume absence, and RTL8187SE QoS queue operation.
