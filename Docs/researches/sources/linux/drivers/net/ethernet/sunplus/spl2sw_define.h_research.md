# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_define.h

## Purpose
This header is the central contract for the Sunplus SP7021 dual Ethernet switch driver. It defines hardware interrupt bits, register field masks, descriptor constants, descriptor layouts, and the shared per-device/per-port driver state used by the Sunplus source files in this group.

## Important APIs/Data Structures
The key structures are `struct spl2sw_common`, `struct spl2sw_mac_desc`, `struct spl2sw_skb_info`, and `struct spl2sw_mac`. `spl2sw_common` owns MMIO base, platform resources, descriptor memory, RX/TX ring cursors, NAPI instances, net devices, MDIO bus, locks, and the enabled-port bitmap. `spl2sw_mac` is the per-netdev private object and stores the port-specific VLAN, PHY, and MAC-address state. Descriptor field macros such as `TXD_OWN`, `RXD_OWN`, `TXD_PKT_LEN`, and `RXD_PKT_SP` encode hardware ownership and packet metadata.

## Control Flow
This file has no executable control flow. It shapes runtime flow by defining ring sizes, queue counts, interrupt classes, and the shared fields updated by descriptor setup, transmit, interrupt, NAPI, MAC, MDIO, and PHY code.

## Dependencies
It depends on kernel bit helpers such as `BIT()` and `GENMASK()` and on types supplied by included Linux networking/platform headers in the C files that include it.

## Integration Points
All Sunplus implementation files include this header directly or indirectly. Descriptor management consumes ring constants and descriptor structures; interrupt and transmit paths consume interrupt/descriptor bit definitions; MAC/MDIO/PHY code consumes register field definitions and common state.

## Risks
The constants are hardware ABI. Wrong bit positions, descriptor lengths, or ring counts can cause DMA corruption, missed interrupts, or packet misrouting. `MAC_RX_LEN_MAX` bounds receive buffers at 2047 bytes, which makes jumbo frame support impossible without coordinated descriptor and buffer changes.

## Test/Build Signals
Build coverage comes from compiling the Sunplus Ethernet driver. Runtime validation should include probe, link up/down, RX/TX traffic on both ports, multicast/promiscuous mode changes, and descriptor error interrupt handling.
