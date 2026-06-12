# Research: sources/linux/drivers/net/ethernet/via/via-rhine.c

## Purpose
This file implements the VIA Rhine PCI/platform Fast Ethernet driver for VT86C100A, VT6102, VT6105-family, integrated southbridge MACs, management adapters, and the VT8500 platform variant.

## Important APIs/Data Structures
Key hardware tables are `rhine_pci_tbl` and `rhine_of_tbl`. `enum rhine_quirks` captures hardware differences such as WOL, force reset, Rhine-I alignment behavior, Tx status writeback race, integrated PHY, management VLAN support, and MMIO enabling. `struct rx_desc` and `struct tx_desc` define DMA descriptors. `struct rhine_private` holds VLAN state, DMA rings, skb arrays, bounce buffers, NAPI state, work items, MII state, stats, thresholds, quirks, and MMIO base. Driver entry points are `rhine_netdev_ops`, `netdev_ethtool_ops`, `rhine_driver_pci`, and `rhine_driver_platform`.

## Control Flow
Module init registers both PCI and platform drivers and applies a DMI-based `avoid_D3` workaround. Probe maps resources, decides quirks from PCI revision or OF data, initializes hardware, reads or randomizes the MAC address, configures MII, registers the netdev, and stores driver data. Open requests IRQ, allocates coherent Rx/Tx rings, allocates Rx buffers and Tx bounce buffers, resets and initializes registers, enables deferred tasks, and starts the queue. IRQ handling disables interrupts and schedules NAPI. NAPI processes Rx packets, Tx completions, error handling, slow events, and re-enables interrupts. Tx maps or copies an skb into a descriptor, handles VLAN tag insertion for management variants, gives ownership to hardware, and wakes the Tx engine. Close disables tasks/NAPI/IRQ, stops the chip, frees rings, and releases IRQ.

## Dependencies
The driver uses PCI, platform/OF IRQ probing, DMA mapping, NAPI, netdevice/etherdevice APIs, MII helpers, ethtool, VLAN acceleration, CRC32 multicast hashing, workqueues, DMI, power management, and low-level I/O accessors. Kconfig requires I/O port support, DMA, and either PCI or the supported OF/platform path.

## Integration Points
Networking integration includes `ndo_open`, `ndo_stop`, `ndo_start_xmit`, `ndo_get_stats64`, VLAN filter callbacks, multicast/RX mode callbacks, MII ioctl, watchdog timeout, and ethtool link/WOL/message-level operations. Hardware integration includes PCI BAR/PIO/MMIO selection, platform resource mapping, MII PHY reads/writes, CAM/VCAM programming, WOL shutdown configuration, and PM suspend/resume.

## Risks
Rhine-I requires aligned buffers and bounce-copy handling, so changes around skb mapping and checksum offload can break older hardware. Tx completion has explicit memory barriers around `cur_tx`/`dirty_tx`; weakening them risks queue stalls or double-free. Interrupt handling maps an extra race bit from `IntrStatus2` on affected Rhine-II hardware. Power management is sensitive to broken BIOSes and `avoid_D3`. VLAN CAM and multicast CAM code has small fixed table limits, causing fallback modes when exceeded.

## Test/Build Signals
Build with `CONFIG_VIA_RHINE`, with and without `CONFIG_VIA_RHINE_MMIO`, and with PCI/platform configurations. Runtime signals include successful PCI or OF probe, MII PHY detection, carrier updates, NAPI RX/TX completion, `ethtool` link settings, VLAN add/remove behavior on management adapters, WOL configuration, suspend/resume, and Tx timeout reset recovery. Hardware-specific coverage should include Rhine-I alignment paths and Rhine-II status-writeback race handling.
