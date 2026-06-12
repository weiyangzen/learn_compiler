# Research: sources/linux/drivers/net/ethernet/via/via-velocity.c

## Purpose
This file implements the VIA Velocity Gigabit Ethernet driver for PCI and OF/platform devices, covering probe, MAC/PHY initialization, DMA rings, NAPI data path, ethtool, WOL, and power management.

## Important APIs/Data Structures
The driver centers on `struct velocity_info` from `via-velocity.h`, with `struct mac_regs` MMIO access, Rx/Tx descriptor rings, option state, MIB counters, PHY status, WOL context, and NAPI. Hardware matching uses `velocity_pci_id_table`, `velocity_of_ids`, and `chip_info_table`. The main entry points are `velocity_netdev_ops`, `velocity_ethtool_ops`, `velocity_pci_driver`, and `velocity_platform_driver`. Configuration is mediated by module parameter arrays for descriptor counts, thresholds, DMA length, IP alignment, flow control, media mode, WOL, and interrupt suppression.

## Control Flow
Module init registers an inetaddr notifier for WOL ARP support, then registers PCI and platform drivers. Probe enables resources, maps MMIO, reads revision/MAC/PHY, applies options, enables netdev features, registers NAPI and the netdev, then powers the chip down until use. Open allocates coherent DMA rings, allocates Rx/Tx metadata, powers to D0, performs cold register initialization, requests IRQ, gives Rx descriptors to hardware, enables interrupts, starts queue, and enables NAPI. Interrupts acknowledge ISR bits, disable interrupts, schedule NAPI, and immediately handle non-data-path errors. NAPI services Rx and Tx, completes polling, and re-enables interrupts. Tx maps the skb and fragments into up to seven hardware buffers, handles VLAN and checksum offload bits, marks ownership, and wakes the Tx queue. Close disables NAPI and interrupts, stops hardware, stores WOL IP if needed, frees IRQ, and releases rings.

## Dependencies
The driver depends on netdevice, PCI, platform/OF address and IRQ helpers, DMA mapping, NAPI, ethtool, MII, VLAN, CRC32, CRC-CCITT, inet address notification, PM sleep, and low-level MMIO access. It includes `via-velocity.h` for all descriptor, register, option, MIB, and private-state definitions.

## Integration Points
Networking integration includes MTU changes up to 9000, checksum offload, scatter-gather, VLAN tag offload/filtering, MII ioctl, netpoll controller support, ethtool link settings/coalescing/stats/WOL, and carrier management. Hardware integration includes CAM/VCAM filters, MII autopolling, queue timers, adaptive interrupts, hardware MIB counters, PHY-specific setup, WOL patterns, context save/restore, and PCI/platform power state handling.

## Risks
The hardware supports at most seven Tx memory segments, so the xmit path linearizes skbs with more than six fragments. Rx buffer alignment requires 64-byte gymnastics and optional IP-header realignment. MTU changes swap live ring state under NAPI and spinlock protection; ordering mistakes could leak DMA mappings or race interrupts. WOL uses static pattern buffers and depends on current IP capture from inetaddr notifications. Error handling includes comments for unported PCI failure handling, so severe controller faults may not integrate with PCI error recovery.

## Test/Build Signals
Build with `CONFIG_VIA_VELOCITY` as a module and built-in, including PCI and OF/platform configurations. Runtime signals include successful probe and D3 idle power-down, open/close ring allocation, RX/TX traffic with checksum and VLAN offloads, jumbo MTU changes, `ethtool -S` hardware MIB values, coalescing changes, MII ioctl access, WOL suspend/resume, and notifier-driven ARP WOL IP capture when PM and INET are enabled.
