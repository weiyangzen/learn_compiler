# Research: sources/linux/drivers/net/ethernet/atheros/atlx/atl2.c

## Purpose

`atl2.c` is the complete PCI network driver for the Attansic/Atheros L2 Fast Ethernet controller. It binds the `PCI_VENDOR_ID_ATTANSIC` / `PCI_DEVICE_ID_ATTANSIC_L2` device, owns netdevice registration, descriptor allocation, interrupt handling, PHY and EEPROM access, ethtool operations, power management, Wake-on-LAN, and module-parameter validation.

## Important APIs/data structures

The main private object is `struct atl2_adapter`, defined in `atl2.h`, with a nested `struct atl2_hw` for MMIO, PCI IDs, PHY state, MAC addresses, flash vendor, and link advertisement state. The driver uses one coherent DMA allocation split into TX data (`txd_ring`), TX status (`txs_ring`), and RX descriptor/data (`rxd_ring`) regions. TX descriptors are byte-stream packet headers plus copied packet data, while TX status and RX status use bitfield structs from `atl2.h`.

The external kernel-facing surfaces are `atl2_driver` (`struct pci_driver`), `atl2_netdev_ops`, and `atl2_ethtool_ops`. Important internal APIs include `atl2_open()`, `atl2_close()`, `atl2_xmit_frame()`, `atl2_intr()`, `atl2_check_link()`, `atl2_reset_hw()`, `atl2_phy_init()`, `atl2_read_phy_reg()`, `atl2_write_phy_reg()`, `atl2_read_eeprom()`, and `atl2_check_options()`.

## Control flow

Probe enables the PCI device, selects 32-bit DMA, requests BAR regions, allocates an Ethernet netdev, maps MMIO, initializes software defaults, initializes the PHY, resets the controller, reads the permanent MAC address, applies module options, sets timers and work items, then registers the netdev. Open allocates the coherent ring block, initializes hardware, programs multicast and VLAN state, initializes ring pointers, configures DMA/MAC registers, requests MSI or shared INTx, starts the watchdog timer, triggers a manual interrupt, and unmasks normal interrupts.

Transmit checks ring space with `TxsFreeUnit()` and `TxdFreeBytes()`, copies the skb into the TX data ring, optionally encodes a VLAN tag in the packet header, clears the next TX status slot, advances the write pointer, rings the mailbox, and consumes the skb. RX interrupt handling walks updated RX descriptors, copies good packets into newly allocated SKBs, attaches VLAN tags, calls `netif_rx()`, updates stats, and advances the RX mailbox. TX interrupt handling consumes hardware status entries, advances TX read state, records packet/error stats, and wakes the queue when space is available.

Link changes are handled by PHY interrupts/manual interrupts scheduling `link_chg_task`, which calls `atl2_check_link()` under `stats_lock`. Reset-worthy PCIe PHY link-down and DMA timeout interrupts schedule `reset_task`, which runs `atl2_down()` then `atl2_up()`.

## Dependencies

This file depends on `atl2.h` and `atlx.h` for register definitions, status bit layouts, common speed constants, PHY constants, and Wake-on-LAN flags. It uses core PCI, DMA mapping, netdevice, ethtool, VLAN, MII ioctl, timers, workqueues, and interrupt APIs. It does not use phylib; PHY access is direct MDIO through device registers.

## Integration points

The PCI subsystem discovers the device through `atl2_pci_tbl` and `module_pci_driver()`. The networking stack enters through `atl2_netdev_ops` and `atl2_ethtool_ops`. Users can tune ring sizing, interrupt moderation, media type, and flash vendor through module parameters. Suspend/resume integrates with PCI PM and Wake-on-LAN by programming `REG_WOL_CTRL`, MAC receive state, PCIe clock-workaround registers, and PCI wake state.

## Risks

The driver is old-style and has several explicit FIXME comments. `atl2_write_eeprom()` is a stub returning success, so ethtool EEPROM writes appear successful without programming hardware. RX and TX packet movement copy whole frames through driver-owned rings rather than mapping skb fragments, which is simple but sensitive to ring pointer arithmetic. Descriptor status structs use C bitfields despite nearby mask/shift TODOs, which can be compiler-layout-sensitive. Link and PHY code relies on direct MDIO polling and delayed timers, so reset/link-change races are guarded mostly by flags and `stats_lock`.

## Test/build signals

Build coverage requires `CONFIG_ATL2` or equivalent driver selection in the kernel tree. Useful static checks include compiling this file with the surrounding Attansic driver headers and checking for bitfield, DMA, and deprecated API warnings. Runtime signals are successful PCI probe, valid MAC read, `register_netdev()` success, link-up/down messages, interrupt activity, successful `ethtool -i`, `ethtool -k`, `ethtool -d`, and traffic through TX/RX while watching netdev stats for RX drops, DMA timeouts, and TX hangs.
