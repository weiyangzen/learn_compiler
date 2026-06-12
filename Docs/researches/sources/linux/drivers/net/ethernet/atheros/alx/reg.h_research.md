# Research: sources/linux/drivers/net/ethernet/atheros/alx/reg.h

## Purpose

`reg.h` is the register-map contract for the `alx` Atheros/Qualcomm Ethernet driver family. It contains no executable code; instead it names PCI device IDs, MMIO register offsets, bit masks, field shifts, default values, timeout constants, descriptor queue registers, interrupt bits, Wake-on-LAN controls, RSS/MSI tables, MIB statistic counters, and PHY/debug-port registers used by implementation files outside this research item.

The file covers AR8161/AR8162/AR8171/AR8172 and Killer E2200/E2400/E2500 identifiers, plus revision encodings and hardware blocks shared with related Atheros L1-family NICs: PCIe power management, MAC, MDIO, SerDes, DMA, TX/RX queues, SRAM partitioning, WOL, RSS, MSI/MSI-X, and PHY tuning.

## Important APIs/Data Structures

This header exports preprocessor constants rather than C APIs or structs. The important groups are:

- Device identity and revision constants: `ALX_DEV_ID_*`, `ALX_PCI_REVID_SHIFT`, and `ALX_REV_*`.
- PCIe and power-management controls: `ALX_DEV_CTRL`, `ALX_PMCTRL`, `ALX_PDLL_TRNS1`, `ALX_MASTER`, `ALX_PHY_CTRL`, and their field masks for ASPM, L0s/L1 entry, clock switching, reset, hibernate, and wake behavior.
- MAC and address filtering registers: `ALX_MAC_CTRL`, `ALX_STAD0`, `ALX_STAD1`, `ALX_HASH_TBL0`, `ALX_HASH_TBL1`, and `ALX_MTU`.
- Descriptor and queue registers: `ALX_RX_BASE_ADDR_HI`, `ALX_TX_BASE_ADDR_HI`, `ALX_RFD_ADDR_LO`, `ALX_RRD_ADDR_LO`, `ALX_TPD_PRI*_ADDR_LO`, producer/consumer index registers, `ALX_TXQ0`, `ALX_TXQ1`, `ALX_RXQ0`, `ALX_RXQ2`, and `ALX_DMA`.
- Interrupt and statistics registers: `ALX_ISR`, `ALX_IMR`, `ALX_INT_RETRIG`, `ALX_SMB_TIMER`, `ALX_MIB_*`, and clock-gating controls.
- Wake and management features: `ALX_WOL0`, `ALX_WOL_CTRL2` through `ALX_WOL_CTRL8`, ACER/magic/timer pattern fields, heartbeat/SWOI keepalive controls, RSS key/indirection registers, MSI map tables, and MSI retransmit settings.
- PHY and MDIO definitions: `ALX_MDIO`, `ALX_MDIO_EXTN`, `ALX_MII_*`, `ALX_MIIDBG_*`, `ALX_MIIEXT_*`, speed/duplex status bits, link interrupt bits, EEE advertisement bits, and analog/debug defaults.

## Control Flow

There is no runtime control flow in this file. The intended flow is compile-time name binding: implementation code reads or writes the offsets defined here, composes register values using masks/shifts, polls timeout constants, and interprets interrupt/statistic bits. Field constants are designed for standard read-modify-write sequences: read register, clear `MASK << SHIFT`, insert new value, and write back.

The register organization implies driver control flow: probe/reset code uses PCIe, master, PHY, and EEPROM/eFuse definitions; open/configure uses descriptor base, queue, MAC, DMA, and interrupt definitions; runtime interrupt handling uses `ALX_ISR`/`ALX_IMR`; suspend/WOL uses PMCTRL, PHY_CTRL, WOL, heartbeat, and ACER definitions; diagnostics and stats use MIB and PHY status constants.

## Dependencies

The header assumes kernel bit helpers such as `BIT()` are available before or through including contexts. It has no direct include of Linux headers in the excerpted file, so users must include it from a context where integer types and bit macros are already available or through companion headers that do so.

Hardware dependencies are stronger than software dependencies: every constant depends on a specific ALX register layout. Several fields are revision-specific, such as comments for B0/C0+ heartbeat/SWOI/WOL registers and special L1F-prefixed heartbeat bits.

## Integration Points

The file is an integration boundary between ALX implementation code and the NIC hardware. It supports:

- PCI ID matching through `ALX_DEV_ID_*`.
- MAC address programming and multicast hash programming through station and hash-table registers.
- Ring setup through descriptor base/high/low address, ring size, and producer/consumer registers.
- Interrupt service through ISR/IMR bits and MSI/MSI-X mapping tables.
- PHY access through MDIO and debug/extension register definitions.
- Runtime statistics through contiguous MIB counter offsets.
- Power management and Wake-on-LAN through PMCTRL, PHY_CTRL, WOL, heartbeat, ACER, and magic pattern fields.

It also exposes an inter-driver register, `ALX_DRV`, for conveying PHY initialization and link advertisement state across driver or firmware ownership transitions.

## Risks

The main risk is silent hardware misprogramming. Register constants have no type checking, and many fields use adjacent bits with similar names; a wrong mask/shift or wrong revision assumption can cause link instability, DMA faults, broken WOL, bad ASPM behavior, or lost interrupts.

Revision-specific comments matter. Some blocks are only valid for B0/C0+ hardware, and applying them blindly to other revisions could touch undefined registers. The heartbeat, SWOI, extended WOL, RSS, and MSI map blocks are especially sensitive because they encode packet memory addresses, pattern lengths, and queue/vector mappings.

Power-management constants are high risk because they control SerDes power, PCIe clock switching, L0s/L1 entry, reset behavior, and wake without PCIe clock. Incorrect values can make devices disappear across suspend/resume or cause intermittent link failures.

## Test/Build Signals

Build validation for this file is indirect: any typo in a referenced macro breaks compilation of implementation files that include it. Because it is a pure register header, there are no standalone unit tests.

Runtime signals for correctness would include successful PCI probe, stable link negotiation, working RX/TX descriptor rings, expected `ethtool -S`/MIB counters, correct interrupt delivery under traffic, suspend/resume without device loss, and Wake-on-LAN behavior for magic/link/pattern events. Hardware coverage should include multiple ALX device IDs and revisions because many constants are revision-dependent.
