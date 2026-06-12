# Research: sources/linux/drivers/net/ethernet/dlink/sundance.c

## Purpose

`sundance.c` implements the PCI Ethernet driver for Sundance ST201 "Alta", D-Link DFE-550/530/580, and compatible IC Plus IP100A Fast Ethernet adapters. It provides a full netdev driver with PCI probing, EEPROM MAC loading, MII PHY discovery, DMA descriptor rings, tasklet-driven RX/TX completion work, ethtool support, Wake-on-LAN, and suspend/resume handling.

## Important APIs/data structures

- `sundance_probe1()` enables the PCI device, maps the selected BAR, reads EEPROM, allocates coherent TX/RX rings, initializes `mii_if_info`, discovers PHY addresses, handles media overrides, resets the ASIC, and registers the netdev.
- `struct netdev_private` holds ring memory, skb arrays, DMA addresses, timer/tasklets, MII state, extra ethtool stats, locks, flow-control/WOL state, and PCI/MMIO references.
- `struct netdev_desc` is the 32-bit descriptor format with next pointer, status, and one fragment address/length pair.
- `netdev_ops` exposes open/close, TX, stats, multicast mode, MII ioctl, MTU change, MAC address setting, TX timeout, and optional netpoll callbacks.
- `ethtool_ops` delegates link settings to generic MII helpers and exposes message level, private statistics, and WOL operations.
- `mdio_read()`, `mdio_write()`, and `mdio_sync()` implement bit-banged MDIO access through the `MIICtrl` register.

## Control flow

During probe, the driver allocates the netdev and rings, registers callbacks, registers the netdev, then scans MII PHYs and applies user media/flow-control overrides. Interface open resets the chip, requests a shared IRQ, initializes RX descriptors and buffers, writes the RX list pointer, programs MAC/MTU/RX mode/DMA polling, resets TX, enables MAC engines, starts a duplex-check timer, and enables interrupts.

TX queues a single skb into the next descriptor, maps it for DMA, schedules `tx_poll()` to chain descriptors and kick `TxListPtr`, and stops the queue near ring exhaustion. Interrupt handling acknowledges status, disables RX interrupts while scheduling `rx_poll()`, consumes TX status/error events, frees completed TX skbs using revision-specific frame-id logic, wakes the queue when space returns, and handles link/stat/PCI error events. `rx_poll()` processes a bounded RX budget, copies small packets when configured, otherwise hands the mapped skb to the stack, refills descriptors, and either reenables interrupts or reschedules itself. Close kills tasklets, stops DMA/MAC, waits for reset completion, frees IRQ/timer, and unmaps all ring skbs.

## Dependencies

The file uses Linux PCI, DMA mapping, netdevice, skbuff, CRC32, ethtool, MII, timer, tasklet, spinlock, delay, and MMIO/PIO helpers. Access mode depends on `CONFIG_SUNDANCE_MMIO`; otherwise the driver uses BAR 0 I/O-style access. WOL support depends on `CONFIG_PM`, and netpoll support depends on `CONFIG_NET_POLL_CONTROLLER`.

## Integration points

The PCI integration is `sundance_driver` plus `module_pci_driver()`, with `sundance_pci_tbl[]` and `MODULE_DEVICE_TABLE()`. The networking integration is `net_device_ops`, `mii_if_info` and generic MII ethtool/ioctl helpers, `netif_rx()`, queue stop/wake, carrier updates, and multicast filter programming. PM integration uses `SIMPLE_DEV_PM_OPS()`; suspend closes the running interface and optionally leaves WOL receive state armed, while resume reopens the device.

## Risks

The driver predates modern NAPI patterns and uses tasklets plus manual interrupt masking, making RX budget and reenable logic sensitive. Ring indices are unsigned counters with modulo arithmetic and revision-specific TX completion rules. TX mapping failures are handled, but descriptor/tasklet ordering depends on barriers around `cur_tx`. Close and suspend call paths overlap, so tasklet, IRQ, timer, and DMA lifetime ordering is important. Some hardware behavior is based on comments and errata, including DFE-580TX reset behavior, fiber defaults, and a documented TX status quirk.

## Test/build signals

Build signals include successful compilation with both MMIO and non-MMIO configurations where applicable, plus `CONFIG_PM` and netpoll variants. Runtime signals include probe logs with MAC/IRQ and PHY discovery, successful open/close, link-change and duplex messages, ethtool link setting via generic MII helpers, RX/TX traffic under interrupt load, TX timeout recovery, WOL option reporting/setting, suspend/resume, multicast/promiscuous filtering, large-MTU behavior up to 8191, and absence of DMA mapping or ring exhaustion warnings.
