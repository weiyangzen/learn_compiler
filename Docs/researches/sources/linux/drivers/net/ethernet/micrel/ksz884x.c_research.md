# Research: sources/linux/drivers/net/ethernet/micrel/ksz884x.c

## Purpose

This file implements the Micrel/Microchip KSZ8841/KSZ8842 PCI Ethernet driver. It binds a PCI device, maps MMIO registers, allocates DMA descriptor rings, registers one or more `net_device` instances, and drives packet TX/RX, PHY configuration, switch configuration, MIB statistics, ethtool operations, Wake-on-LAN, suspend, and resume. KSZ8841 is treated as a single-port MAC/PHY device, while KSZ8842 can expose either one aggregate interface or two per-port interfaces for its integrated two-port switch.

## Important APIs/Data Structures

- `struct ksz_hw_desc`, `struct ksz_sw_desc`, `struct ksz_desc`, `struct ksz_dma_buf`, and `struct ksz_desc_info` model the hardware DMA rings, cached descriptor state, SKB/DMA mappings, ring indexes, and descriptor ownership transitions.
- `struct ksz_hw` is the central hardware state: MMIO base, descriptor rings, interrupt masks, switch pointer, per-port MIB state, MAC address tables, RX/TX control words, feature/workaround flags, multicast state, and device count.
- `struct ksz_switch`, `struct ksz_port_cfg`, `struct ksz_mac_table`, and `struct ksz_vlan_table` hold KSZ8842 switch state for static MAC, VLAN, priority, STP, broadcast storm, and per-port settings.
- `struct dev_info` is the shared adapter object behind all netdevs for one PCI function; it owns locks, tasklets, timers, work items, descriptor memory, WOL state, and the active RX handler.
- `struct dev_priv` is per-netdev state and connects a Linux netdev to a logical `struct ksz_port`, MII callbacks, message level, link state, and multicast/promiscuous accounting.
- `netdev_ops` wires the driver into the networking stack via open/close, TX, timeout, stats, MTU, feature changes, MAC address changes, MII ioctls, RX mode, and optional netpoll.
- `netdev_ethtool_ops` exposes link settings, registers, EEPROM, WOL, pause parameters, rings, string sets, and MIB statistics.
- `pci_device_driver` binds PCI IDs `0x8841` and `0x8842` under vendor `0x16c6` and provides PM hooks through `SIMPLE_DEV_PM_OPS`.

## Control Flow

PCI probe starts in `pcidev_init()`: enable the device, set a 32-bit DMA mask, reserve BAR0 memory, map registers, call `hw_init()` for chip detection and revision workarounds, size KSZ8841/KSZ8842 port and MIB topology, allocate descriptors with `ksz_alloc_mem()`, read or override MAC addresses, initialize hardware/switch defaults, create one or more Ethernet devices, and register each netdev. Removal through `pcidev_exit()` unregisters netdevs, unmaps MMIO, frees DMA/SKB resources, releases the region, drops PCI references, and frees switch/platform memory.

Opening a netdev runs `netdev_open()`. The first open calls `prepare_hardware()`, which requests the shared IRQ, initializes tasklets, resets hardware, programs descriptor bases, configures RX size handling, and populates RX buffers. The open path then wakes the requested port, sets STP state for multi-device mode, configures link speed or forced link, enables DMA and interrupts, starts MIB and port monitor timers, sets carrier state, and starts the transmit queue. `netdev_close()` reverses this per port and, on the last close, disables interrupts/DMA, stops timers and tasklets, frees the IRQ, cleans TX descriptors, resets rings, and clears switch static MAC entries when STP support is active.

TX begins in `netdev_tx()`. It applies the small-packet workaround when required, reserves descriptor capacity with `hw_alloc_pkt()`, copies or linearizes if descriptor count or IPv6 checksum constraints require it, maps SKB data/fragments for DMA in `send_packet()`, sets checksum-generation flags, assigns destination switch port when needed, and releases the final descriptor through `hw_send_pkt()`. TX completion is interrupt-driven: `netdev_intr()` masks TX interrupts and schedules `tx_proc_task()`, which acknowledges TX bits, calls `tx_done()`, cleans descriptors with `transmit_cleanup()`, and wakes stopped queues.

RX is also interrupt/tasklet based. `netdev_intr()` masks RX interrupts and schedules `rx_proc_task()`. That tasklet invokes the active receive function, selected by topology and huge-frame mode: `dev_rcv_packets()`, `port_rcv_packets()`, or `dev_rcv_special()`. Each walks descriptors until a hardware-owned descriptor is reached, routes packets to the correct netdev in multi-device mode, calls `rx_proc()` to copy packet payload into a fresh SKB, updates stats, submits through `netif_rx()`, and returns descriptors to hardware. RX overrun and stopped conditions are handled by `hw_resume_rx()` and `handle_rx_stop()`.

Periodic control flow comes from `mib_monitor()` and `dev_monitor()`. MIB work reads counters incrementally and services ethtool stat waits; the device monitor polls link when link interrupts are not known to work. Suspend closes running netdevs and arms WOL/PME if enabled; resume disables wakeup and reopens attached netdevs.

## Dependencies

The driver depends on Linux PCI, DMA mapping, netdevice, ethtool, MII, interrupt, tasklet, timer, waitqueue, workqueue, skbuff, etherdevice, CRC, and MMIO access APIs. Hardware access is primarily `readb/readw/readl` and `writeb/writew/writel` against the mapped BAR. It relies on kernel helpers such as `alloc_etherdev()`, `register_netdev()`, `request_irq()`, `dma_alloc_coherent()`, `dma_map_single()`, `mii_ethtool_*()`, `netif_rx()`, and `ether_crc()`.

## Integration Points

- PCI core discovers supported KSZ8841/KSZ8842 devices through `MODULE_DEVICE_TABLE(pci, pcidev_table)` and `module_pci_driver()`.
- Linux networking calls `netdev_ops` for lifecycle, TX, RX mode, MTU, feature, MAC, stats, and ioctl behavior.
- Ethtool calls `netdev_ethtool_ops` for diagnostics, link settings, WOL, EEPROM, pause, rings, and MIB statistics.
- MII integration is provided through `mii_if_info` callbacks backed by `mdio_read()` and `mdio_write()`.
- Multi-device and STP behavior is influenced by module parameters `multi_dev`, `stp`, `fast_aging`, `macaddr`, `mac1addr`, and `message`.
- Power management uses PCI driver PM callbacks, WOL control registers, and `device_wakeup_enable()/disable()`.

## Risks

- Descriptor ownership, DMA mapping lifetime, and ring indexes are tightly coupled; errors can leak SKBs, double-unmap DMA, or stall queues.
- RX processing copies from DMA-backed SKBs into new SKBs, so buffer sizing and MTU changes must stay synchronized with descriptor initialization.
- Multi-device KSZ8842 mode shares one hardware instance, interrupt, descriptor set, MTU, and multicast hash table across multiple netdevs; per-port operations can affect sibling interfaces.
- Some behavior is driven by hardware errata workarounds (`SMALL_PACKET_TX_BUG`, half-duplex signaling, RX huge frame mode), making revision detection important.
- WOL ARP programming uses a static placeholder IPv4 address in both ethtool and suspend paths, explicitly marked as needing a real address source.
- `netdev_close()` includes a timing delay for receive tasklet self-scheduling, so race assumptions around tasklet shutdown are important.
- EEPROM write support can alter persistent device data and relies on the driver's bit-banged EEPROM sequencing.

## Test/Build Signals

- Build coverage should include PCI, netdevice, ethtool, MII, and DMA APIs used by this standalone driver.
- Runtime probe logs include the detected KSZ8841/KSZ8842 banner, MMIO address, IRQ, and chip-not-detected failure.
- Useful functional signals are successful `register_netdev()`, netdev open/close, link carrier changes, RX/TX packet counters, ethtool register dumps, ethtool MIB stats, pause/WOL settings, and suspend/resume with WOL enabled.
- Stress points include small packets, fragmented SKBs, checksum offload, RX overrun, TX timeout recovery, MTU changes near huge-frame threshold, multicast/promiscuous transitions, and KSZ8842 multi-interface operation.
