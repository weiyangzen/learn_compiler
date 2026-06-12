# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_driver.c

## Purpose
This file is the platform driver and Linux netdev frontend for the Sunplus SP7021 dual Ethernet switch. It handles probe/remove, netdev registration, open/stop, transmit, MAC address setup, timeout recovery, NVMEM MAC loading, and device-tree port discovery.

## Important APIs/Data Structures
The primary public integration is `module_platform_driver(spl2sw_driver)`. Netdev callbacks include `spl2sw_ethernet_open()`, `spl2sw_ethernet_stop()`, `spl2sw_ethernet_start_xmit()`, `spl2sw_ethernet_set_rx_mode()`, `spl2sw_ethernet_set_mac_address()`, and `spl2sw_ethernet_tx_timeout()`. It uses `struct spl2sw_common` as shared device state and `struct spl2sw_mac` as `netdev_priv()`.

## Control Flow
Probe allocates common state, maps registers, gets IRQ/clock/reset, resets hardware, requests the IRQ, initializes descriptors/MAC/MDIO, discovers `ethernet-ports`, creates one netdev per valid port, assigns port VLAN routing metadata, programs MAC table entries, connects PHYs, and enables RX/TX NAPI. Open marks a port enabled, starts hardware, unmasks RX/TX interrupts, starts PHY, and starts the queue. Transmit pads short SKBs, DMA maps data, fills the next TX descriptor, advances the ring, possibly stops the queue, and triggers hardware transmission. Stop clears the enabled port, stops PHY and hardware. Timeout soft-resets MAC and wakes queues.

## Dependencies
It depends on platform, OF, NVMEM, reset, clock, netdev, PHY, DMA, descriptor, MAC, MDIO, interrupt, and PHY helper APIs.

## Integration Points
It orchestrates all Sunplus files in this group. Device tree must provide MMIO, IRQ, clock/reset, `mdio`, `ethernet-ports`, `port` children, `phy-mode`, `phy-handle`, and optional NVMEM MAC cells.

## Risks
Resource unwinding skips descriptor free on some MDIO/port setup failures after descriptors are allocated. The static two-port VLAN mapping is tightly coupled to hardware assumptions. TX uses one shared TX ring for both netdevs, so queue stop/wake behavior must stay synchronized across ports.

## Test/Build Signals
Build with `sunplus` Ethernet enabled. Runtime signals include successful platform probe from DT, netdev registration for each valid port, valid/random MAC handling, PHY link state, TX/RX traffic per port, interface up/down, and timeout recovery.
