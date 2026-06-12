# Research: sources/linux/drivers/net/ethernet/atheros/atlx/atl1.c

## Purpose

`atl1.c` is the complete driver implementation for the Attansic/Atheros L1 Gigabit Ethernet controller in the `atlx` directory. It combines hardware access, EEPROM/SPI/MAC-address handling, PHY setup, netdev lifecycle, DMA ring management, interrupt/NAPI RX/TX processing, power management, WOL, ethtool operations, and PCI driver registration.

## Important APIs and Data Structures

The file registers `atl1_driver`, a `struct pci_driver`, and `atl1_netdev_ops`, a `struct net_device_ops`. It also defines `atl1_ethtool_ops` with driver info, WOL, message level, register dump, ring parameters, pause parameters, stats strings, nway reset, and link settings.

Important hardware functions include `atl1_reset_hw`, `atl1_check_eeprom_exist`, `atl1_read_eeprom`, `atl1_spi_read`, `atl1_get_permanent_address`, `atl1_read_mac_addr`, `atl1_read_phy_reg`, `atl1_write_phy_reg`, `atl1_phy_leave_power_saving`, `atl1_phy_reset`, `atl1_phy_setup_autoneg_adv`, `atl1_setup_link`, `atl1_init_hw`, `atl1_get_speed_and_duplex`, and `atl1_set_mac_addr`.

Important runtime structures are defined in `atl1.h` and used here: `struct atl1_adapter`, `struct atl1_hw`, `struct atl1_tpd_ring`, `struct atl1_rfd_ring`, `struct atl1_rrd_ring`, `struct atl1_ring_header`, `struct atl1_buffer`, `struct tx_packet_desc`, `struct rx_free_desc`, `struct rx_return_desc`, `struct coals_msg_block`, `struct stats_msg_block`, and software stats.

Module parameters include `int_mod_timer` and `debug`. `atl1_check_options` validates interrupt moderation per board. The file includes `atlx.c` directly as a temporary shared-code mechanism and uses aliased/shared helpers such as `atlx_irq_enable`, `atlx_irq_disable`, `atlx_set_multi`, `atlx_restore_vlan`, `atlx_ioctl`, and `atlx_tx_timeout`.

## Control Flow

Probe enables the PCI device, restricts DMA to 32 bits, requests regions, allocates and initializes a netdev, maps MMIO, reads device revision, sets default descriptor counts, wires MII/netdev/NAPI/ethtool operations, initializes software defaults, sets netdev feature flags and MTU bounds, resets GPHY/MAC, reads or synthesizes a MAC address, validates options, initializes hardware and PHY, applies a PCIe patch, initializes timers and workqueues, registers the netdev, and applies a VIA interrupt workaround.

Open allocates the shared coherent descriptor/message block area and calls `atl1_up`. `atl1_up` restores multicast/VLAN state, resets ring pointers, allocates RX buffers, configures hardware registers, tries MSI before shared IRQ fallback, requests the IRQ, enables NAPI and interrupts, checks link, and starts the TX queue. Down disables NAPI, stops the queue, deletes the PHY timer, disables/free IRQ, disables MSI, resets hardware, clears CMB interrupt status, drops carrier, and cleans TX/RX rings. Close additionally frees ring resources.

Hardware initialization clears multicast hash registers, initializes flash opcodes, enables PHY link-change interrupts, leaves PHY power saving, advertises selected speeds/flow control, resets PHY, and records `phy_configured`. Link checking reads BMSR twice, resolves speed/duplex through the PHY status register, configures MAC control on changes, sets carrier, or schedules a delayed PHY reconfiguration timer if forced media and actual link differ.

RX processing allocates RFD skbs with DMA mappings, polls RRD descriptors in `atl1_intr_rx`, retries briefly for incompletely DMAed descriptors, handles bad descriptor state, drops hard-error frames, unmaps DMA, trims FCS, applies checksum/VLAN metadata, and submits packets with `netif_receive_skb`. TX processing computes descriptor count, applies TSO or checksum offload metadata, DMA maps skb head and fragments into TPD entries, queues descriptors, updates the mailbox, and later unmaps/completes skbs based on the CMB TX consumer index.

Interrupt handling reads interrupt status from the CMB, clears selected CMB bits, acknowledges hardware ISR status with interrupt-disable semantics, updates SMB stats, handles PCIe linkdown and DMA reset conditions by disabling interrupts and scheduling reset work, processes link-change events, schedules NAPI for CMB RX/TX, handles RX exceptions, and reenables non-CMB interrupt delivery. NAPI calls RX and TX cleanup, completes when under budget, then reenables the normal mask if interrupts are still enabled.

PM suspend detaches the netdev, downs the running interface, programs WOL magic or link-change state depending on link and configured wake flags, configures MAC receive mode for wake, forces PCIe receive detect, or disables WOL and marks PHY unconfigured. Resume clears WOL, resets hardware, brings the interface up if running, and reattaches the netdev. Shutdown reuses suspend and places PCI into D3hot.

## Dependencies

The file depends on Linux kernel PCI, netdevice, NAPI, DMA mapping, skb, VLAN, MII, ethtool, timers, workqueues, PM, interrupt, checksum, and module APIs. It includes `atl1.h`, which in turn includes `atlx.h`, and it directly includes `atlx.c` for shared ATLX helper implementation. Hardware constants, descriptor formats, ring structures, message blocks, and adapter state come from `atl1.h` and shared ATLX definitions.

## Integration Points

The PCI subsystem integrates through the device ID table for `PCI_DEVICE_ID_ATTANSIC_L1`, probe/remove/shutdown, PM ops, BAR mapping, MSI/shared IRQ, and DMA mask setup. The network stack integrates through netdev ops, NAPI, queue/carrier control, feature flags, VLAN acceleration, checksum and TSO offload, MII ioctl, netpoll, and ethtool.

Hardware integration is direct MMIO and MDIO access to reset, idle status, VPD/SPI, MAC address, multicast hash, descriptor base, mailbox, IPG/IFG, half-duplex, interrupt moderation, MTU, RX/TX queue, DMA, CMB/SMB, WOL, and PHY registers. Shared `atlx` helper integration covers common multicast, VLAN, ioctl, timeout, link-change work, and interrupt-mask operations.

## Risks

The file has a large hardware surface with many ordering-sensitive MMIO writes. The coherent ring block packs TPD, RFD, RRD, CMB, and SMB with alignment adjustments; mistakes can corrupt DMA-visible data. The driver limits DMA to 32 bits because of a shared high-address register, so changing DMA behavior would require broad hardware validation.

RX descriptor handling has workaround logic for potentially incomplete RRD DMA and known checksum-flag hardware bugs. Incorrect assumptions can drop valid packets or pass corrupted packets. TX mapping and descriptor count logic must match TSO/checksum offload encoding; DMA-map failure paths must unwind exactly or leak mappings.

Interrupt handling uses CMB status, hardware ISR writes, NAPI masking, MSI fallback, and shared helper masks. Races around `int_enabled`, CMB bit clearing, or NAPI scheduling can lose interrupts or cause spurious interrupts. Reset work downs and ups the device from a workqueue after PCIe/DMA errors; repeated hardware errors can cause visible link/device flapping.

The direct inclusion of `atlx.c` is unusual and increases build/maintenance coupling. PM/WOL paths program only supported wake modes and manipulate PHY/MAC state without full PCI save/restore logic in this file, so platform-specific suspend behavior is a risk area.

## Test and Build Signals

Build signals include successful compilation when `CONFIG_ATL1` selects `atl1.o`, no duplicate symbol issues from including `atlx.c`, and all ethtool/netdev/PM APIs matching the kernel version. Runtime validation should cover PCI probe/remove, valid MAC retrieval from EEPROM/SPI/register fallback, open/close resource allocation, MSI and shared IRQ paths, link up/down and forced speed settings, sustained RX/TX with NAPI, TX checksum and TSO, RX checksum and VLAN delivery, multicast/promiscuous mode through shared helpers, ring parameter changes through ethtool, register dumps avoiding reserved ranges, suspend/resume/WOL, MTU changes, and reset recovery after simulated DMA/PCIe error interrupts.
