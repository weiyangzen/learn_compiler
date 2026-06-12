# Research: sources/linux/drivers/net/ethernet/dlink/dl2k.c

## Purpose

`dl2k.c` implements the PCI Ethernet driver for D-Link DL2000/Rio-family gigabit adapters and compatible Sundance/IP1000A devices. It binds PCI IDs from `dl2k.h`, allocates a `net_device`, maps device registers, manages coherent TX/RX descriptor rings, reads EEPROM identity data, programs PHY/PCS media settings, and exposes netdev, ethtool, MII ioctl, interrupt, timer, and power-management operations.

## Important APIs/data structures

- `rio_probe1()` is the PCI probe entry. It enables the PCI function, requests regions, maps BARs, allocates `struct net_device`, initializes `struct netdev_private`, allocates coherent rings, parses EEPROM, discovers the PHY, and registers the device.
- `netdev_ops` wires the Linux networking entry points: `rio_open`, `start_xmit`, `rio_close`, `get_stats`, `set_multicast`, `rio_ioctl`, and `rio_tx_timeout`.
- `ethtool_ops` exposes driver info, link state, and link settings via `rio_get_link_ksettings()` and `rio_set_link_ksettings()`.
- `alloc_list()`, `free_list()`, `rio_reset_ring()`, and `desc_to_dma()` manage descriptor ring initialization, DMA mappings, and skb ownership.
- `mii_read()`, `mii_write()`, `mii_set_media()`, `mii_get_media()`, and their PCS variants implement serial PHY management and media negotiation.
- Module parameters include per-card `mtu`, `media`, `vlan`, and `jumbo`, plus global flow-control, copy threshold, and interrupt coalescing knobs.

## Control flow

Probe starts with PCI enable/request/map, then seeds driver state from module parameters. It allocates TX and RX coherent descriptor rings, reads EEPROM to set MAC/name/LED mode, finds the MII PHY, classifies copper versus fiber media, and registers the netdev. Opening the interface allocates RX skb buffers, resets/programs hardware, requests the shared IRQ, starts a one-second recovery timer, starts the netdev queue, and enables the default interrupt mask.

Transmit maps the skb data into the next TX descriptor, applies optional VLAN insertion metadata, requests DMA polling, schedules a countdown interrupt, and stops the queue when the ring is nearly full or the 10 Mbps workaround requires single-descriptor operation. The interrupt handler acknowledges masked status bits, drains RX completions through `receive_packet()`, frees completed TX skbs through `rio_free_tx()`, handles TX errors, and delegates link/stat/host events to `rio_error()`. RX processing either copies small packets below `copy_thresh` or passes the mapped skb upward, then refills descriptors. Close disables queue and hardware, frees IRQ/timer, and releases mapped skb buffers; remove unregisters the netdev and frees coherent rings and BAR mappings.

## Dependencies

The file depends directly on `dl2k.h` for register offsets, descriptor layout, private state, PCI IDs, constants, and device-specific bit definitions. It uses Linux PCI, DMA mapping, netdevice, ethtool, MII, timer, spinlock, skb, CRC, and MMIO helpers. Runtime behavior depends on hardware EEPROM contents, MII/PCS PHY registers, and optional RMON MMIO support for a specific D-Link device/revision.

## Integration points

The driver integrates with the PCI core through `struct pci_driver rio_driver` and `module_pci_driver()`. It integrates with the netdev stack through `net_device_ops`, `netif_start_queue()`, `netif_rx()`, carrier updates, multicast mode programming, and watchdog timeouts. Userspace integration is through ethtool link settings and legacy MII ioctls. Power management uses `DEFINE_SIMPLE_DEV_PM_OPS()` when `CONFIG_PM_SLEEP` is enabled.

## Risks

The TX/RX paths use manual ring arithmetic and direct descriptor status polling, so off-by-one and wraparound behavior are high-risk areas. DMA mapping failures are handled on RX allocation but TX mapping is not checked in `start_xmit()`. Several hardware workarounds are embedded, including IP1000A PHY magic and 10 Mbps TX coalescing restrictions, so changes can regress old revisions. Statistics registers appear read-to-clear, making concurrent or reordered stats access risky. Suspend/resume resets ring state and hardware without reallocating skbs, so descriptor and mapping assumptions must remain aligned with open/close behavior.

## Test/build signals

Build coverage comes from compiling the `dl2k` driver in a Linux kernel configuration that includes this PCI Ethernet driver. Useful runtime signals are successful probe logs with adapter name/MAC/IRQ, PHY discovery success, interface open/close without DMA or IRQ errors, link-up/link-down messages, TX watchdog absence, ethtool link-setting round trips, MII ioctl behavior, multicast/promiscuous mode changes, jumbo/VLAN module-parameter paths, and suspend/resume on hardware or PCI test infrastructure.
