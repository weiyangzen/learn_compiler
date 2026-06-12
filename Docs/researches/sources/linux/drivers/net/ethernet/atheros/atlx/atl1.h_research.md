# Research: sources/linux/drivers/net/ethernet/atheros/atlx/atl1.h

## Purpose

`atl1.h` is the ATL1-specific hardware and driver-state header for the Atheros/Attansic L1 Gigabit Ethernet driver. It maps common ATLX helper names to ATL1 implementations, declares cross-file static helper prototypes for the direct-include build style, defines ATL1 register bits and descriptor formats, and declares the adapter, hardware, ring, buffer, message block, and statistics structures used by `atl1.c`.

## Important APIs and Data Structures

The header aliases shared ATLX names such as `atlx_adapter`, `atlx_hw`, `atlx_check_link`, `atlx_read_phy_reg`, `atlx_set_mac`, and multicast helpers to ATL1-specific symbols. It declares static prototypes for `atl1_hash_mc_addr`, `atl1_hash_set`, `atl1_set_mac_addr`, `atl1_mii_ioctl`, and `atl1_check_link`, which are needed because `atl1.c` directly includes shared ATLX implementation code.

Hardware definitions cover idle status, MAC control, WOL, SRAM partitioning, descriptor base/size registers, TXQ/RXQ/DMA/CMB/SMB/mailbox registers, interrupt status/masks, MAC stats ranges, hardware offset registers, MII/PHY registers, media types, autonegotiation defaults, and jumbo/descriptor limits.

Descriptor and state structures include `struct stats_msg_block`, `struct coals_msg_block`, `struct rx_return_desc`, `struct rx_free_desc`, `struct tx_packet_desc`, `struct atl1_ring_header`, `struct atl1_buffer`, `struct atl1_tpd_ring`, `struct atl1_rfd_ring`, `struct atl1_rrd_ring`, `struct atl1_cmb`, `struct atl1_smb`, `struct atl1_sft_stats`, `struct atl1_hw`, and `struct atl1_adapter`.

## Control Flow

The header has no executable control flow, but it encodes the data flow for the driver. RX hardware writes RRDs and CMB status, software consumes RRDs and replenishes RFDs, TX software fills TPDs and hardware advances the CMB TX consumer index, and mailbox fields communicate producer/consumer indexes to the device. Register masks direct runtime branches in the implementation for interrupts, link state, WOL, queue enablement, DMA mode, checksum offload, TSO, VLAN, and multicast filtering.

The aliased ATLX symbols also shape compile-time flow: shared code can refer to generic `atlx_*` names while building into the ATL1 translation unit as ATL1-specific operations.

## Dependencies

The header includes Linux compiler, ethtool, VLAN, MII, module, skb, spinlock, timer, type, and workqueue headers, plus `atlx.h`. It depends on Ethernet constants, DMA address types, atomic counters, NAPI, netdev, PCI, MII, and shared ATLX definitions such as common register fields and wake constants.

## Integration Points

`atl1.c` consumes nearly every structure and macro in this file for hardware configuration, RX/TX ring management, interrupt handling, stats, PM, and ethtool. Shared ATLX code integrates through the macro aliases at the top of the file and expects the adapter and hardware type names to resolve to ATL1 definitions.

The Linux network stack integration is reflected in `struct atl1_adapter`, which embeds `struct net_device`, `struct pci_dev`, NAPI, work items, timer, MII info, locks, ring state, message blocks, WOL state, offload stats, and hardware state.

## Risks

This header is both a hardware ABI map and a shared-code compatibility layer. Incorrect register offsets, masks, shifts, or descriptor bit definitions can break hardware programming in ways that compile cleanly. Structure layout changes are risky because descriptors and message blocks are DMA-visible; `struct rx_free_desc` is explicitly packed.

The macro aliasing approach can hide dependencies between `atl1.c` and shared ATLX implementation code, making refactors prone to subtle symbol or type mismatches. Interrupt masks and descriptor constants are used by performance-critical and race-sensitive paths, so any change requires runtime testing on hardware.

## Test and Build Signals

Build signals include successful compilation of `atl1.c` with shared ATLX code included, correct resolution of all aliased `atlx_*` names, and no layout warnings for packed DMA descriptors. Runtime signals include correct descriptor ring programming, RX/TX completion, stats DMA through SMB/CMB, multicast hash programming, interrupt masking, WOL behavior, ethtool register/stat output, and stable operation across MTU, ring-size, and speed/duplex changes.
