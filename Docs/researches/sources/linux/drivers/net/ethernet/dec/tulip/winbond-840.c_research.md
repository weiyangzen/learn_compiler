# Research: sources/linux/drivers/net/ethernet/dec/tulip/winbond-840.c

## Purpose
`winbond-840.c` is a standalone PCI driver for Winbond W89c840 and compatible Compex RL100-ATX adapters. The chip is Tulip-like but differs in multicast/station address registers, ring mode, 1 KB transmit buffer limits, and a transmit FIFO corruption erratum.

## Important APIs/Data Structures
`struct netdev_private` holds Rx/Tx rings, DMA addresses, skb arrays, stats, media timer, lock, chip flags, PCI device, CSR6 shadow, ring indices, Tx queue byte count, MII information, and MMIO base.

`struct w840_rx_desc` and `struct w840_tx_desc` are Tulip-style descriptors. `enum w840_offsets` defines register offsets such as `IntrStatus`, `NetworkConfig`, `IntrEnable`, `MulticastFilter0/1`, and `StationAddr`. `enum chip_capability_flags` marks MII presence, broken Tx FIFO, and duplex quirks.

Main entry points include `w840_probe1()`, `netdev_open()`, `start_tx()`, `intr_handler()`, `netdev_rx()`, `netdev_close()`, `tx_timeout()`, MII ioctl and ethtool callbacks, plus suspend/resume.

## Control Flow
Probe enables PCI with managed helpers, maps the configured Tulip BAR, reads three EEPROM words for the MAC, resets the chip, initializes private state and MII callbacks, applies module duplex options, registers the netdevice, and scans for one MII PHY.

Open resets the chip, requests IRQ, allocates coherent ring descriptors, initializes registers under lock, starts the queue, and arms a media timer. Register initialization writes the station address, bus configuration, ring addresses, CSR6 mode built from `update_link()` and receive mode, interrupt masks, and Rx poll demand.

Transmit maps skb data, fills one descriptor using one or two buffers when the packet exceeds `TX_BUFLIMIT`, sets ownership under lock after advancing `cur_tx`, kicks Tx demand, tracks queued bytes, and stops the queue when ring or FIFO limits require it. Interrupt handling acknowledges status, processes Rx, restarts Rx on no-buffer, frees completed Tx descriptors, handles abnormal events, and throttles interrupt work with a GPTimer when overloaded.

The media timer calls `update_link()` and `update_csr6()` every 10 seconds. `update_link()` uses MII BMSR/LPA, with a Davicom PHY special case, to update speed and duplex bits.

## Dependencies
This file depends on Linux PCI, netdevice, DMA mapping, MII helpers, ethtool, timers, CRC32, RTNL for suspend/resume, and `tulip.h` for shared descriptor/status constants while overriding `PKT_BUF_SZ`.

## Integration Points
The netdevice ops expose open/stop/transmit/stats/filter/ioctl/timeout behavior. Ettool uses the generic MII helpers through `struct mii_if_info`. The PCI driver uses `module_pci_driver(w840_driver)`. Suspend/resume coordinate `netif_device_detach()`, interrupt synchronization, ring freeing, and timer rearming.

## Risks
The documented Tx FIFO bug is central: queue throttling uses `tx_q_bytes` and `TX_BUG_FIFO_LIMIT` to avoid corruption. Tx descriptor ordering is race-prone and protected by explicit comments and memory barriers. Rx DMA unmap/free uses skb lengths in cleanup paths, which must match mapped sizes. EEPROM and MDIO are bit-banged and timing-sensitive. Suspend/resume relies on strict no-hardware-access-after-detach rules.

## Test/Build Signals
Build signals include module parameters, PCI device table, `net_device_ops`, ethtool ops, PM ops, and `module_pci_driver`. Runtime signals include probe MII logs, media timer logs, link up/down logs, Tx timeout ring dumps, abnormal interrupt diagnostics, and Rx/Tx statistics. Validation should exercise high-throughput Tx to check FIFO throttling, MII autonegotiation and forced duplex, multicast filtering, interrupt overload throttling, timeout reset, and suspend/resume.
