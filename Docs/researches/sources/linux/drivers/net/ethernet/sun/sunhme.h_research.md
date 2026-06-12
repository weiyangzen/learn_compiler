# Research: sources/linux/drivers/net/ethernet/sun/sunhme.h

## Purpose
This header defines the register map, descriptor formats, ring constants, transceiver state, private driver state, flags, and alignment helpers for the Sun Happy Meal Ethernet driver.

## Important APIs/Data Structures
Hardware structures include `struct happy_meal_rxd`, `struct happy_meal_txd`, and `struct hmeal_init_block`. Driver state is held in `struct happy_meal`, which stores MMIO register windows, DMA descriptor block, SKB rings, ring indices, locks, transceiver fields, cached MII registers, link timer state, device pointers, and optional Quattro membership. `struct quattro` groups four HME netdevices and records the parent bus device.

The header defines register offsets and bit fields for global registers, ETX/ERX DMA engines, BigMAC registers, MIF transceiver registers, descriptors, ring sizes, RX buffer alignment, and state flags such as `HFLAG_AUTO`, `HFLAG_FULL`, `HFLAG_PCI`, and `HFLAG_QUATTRO`. `happy_meal_alloc_skb` aligns RX buffers to the 64-byte boundary expected by hardware.

## Control Flow
The header describes required control flow rather than implementing it. Rings must be 2K aligned, RX buffers 64-byte aligned, and descriptor addresses must be written before ownership bits. `ERX_CFG_DEFAULT` derives the receiver DMA configuration from the selected ring size and checksum offset. `TX_BUFFS_AVAIL`, `NEXT_RX`, and `NEXT_TX` encode ring producer/consumer movement.

## Dependencies
It includes `<linux/pci.h>` and is used by the C file along with kernel netdevice, DMA, timer, MII, OF, and bus support. Some fields and Quattro range storage are conditional on CONFIG_SBUS and CONFIG_PCI.

## Integration Points
`sunhme.c` consumes these definitions for all hardware programming and private-state management. Netdevice private data is a `struct happy_meal`; QFE probe code fills `struct quattro`; RX/TX code uses descriptor constants; PHY and ethtool code use the transceiver and timer state fields.

## Risks
Ring sizes are compile-time constrained and tied to register encodings. Alignment and ownership rules are critical for avoiding hardware races. `hme32` is a bitwise type, so accessors must preserve bus endian semantics. The `happy_meal` structure mixes SBUS and PCI-only fields under conditional compilation, making build matrix coverage important.

## Test/Build Signals
Compiling `sunhme.c` under CONFIG_SBUS, CONFIG_PCI, and combined SBUS/PCI configurations validates the conditional layout and accessors. Runtime signals include stable descriptor ring operation, aligned RX SKBs, QFE port grouping, and correct link timer transitions among `arbwait`, `lupwait`, `ltrywait`, and `asleep`.
