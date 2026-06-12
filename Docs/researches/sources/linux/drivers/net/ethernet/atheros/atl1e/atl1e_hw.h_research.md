# Research: sources/linux/drivers/net/ethernet/atheros/atl1e/atl1e_hw.h

## Purpose

`atl1e_hw.h` is the hardware contract header for the Atheros/Attansic L1E-style Ethernet driver. It declares the low-level hardware service functions used by the driver and defines the register offsets, bit masks, PHY/MII constants, interrupt bits, descriptor/DMA control fields, and wake/power-management controls needed to program the NIC. The file is not executable by itself; its value is in centralizing the numeric hardware interface that implementation files use through MMIO and MDIO accessors.

## Important APIs and Data Structures

The header forward-declares `struct atl1e_adapter` and `struct atl1e_hw`, then exposes hardware-facing routines such as `atl1e_reset_hw`, `atl1e_init_hw`, `atl1e_read_mac_addr`, `atl1e_get_speed_and_duplex`, `atl1e_read_phy_reg`, `atl1e_write_phy_reg`, `atl1e_phy_init`, `atl1e_force_ps`, and `atl1e_restart_autoneg`. These declarations form the boundary between netdev lifecycle code and lower-level hardware/PHY code.

Most definitions are register and bitfield APIs rather than C structs. Important groups include PCI capability and VPD/SPI/TWSI registers, master reset and timer registers, GPHY control and power-state bits, MDIO control fields, MAC control bits, WOL controls, descriptor base registers, RX page registers, RSS/hash registers, TXQ/RXQ/DMA control fields, mailbox and interrupt status/mask bits, debug/status register ranges, and MII PHY-specific register constants.

The interrupt definitions include individual ISR causes such as `ISR_SMB`, `ISR_GPHY`, `ISR_DMAR_TO_RST`, `ISR_DMAW_TO_RST`, `ISR_RX_PKT`, `ISR_TX_PKT`, `ISR_PHY_LINKDOWN`, and `ISR_DIS_INT`. `IMR_NORMAL_MASK`, `ISR_TX_EVENT`, and `ISR_RX_EVENT` summarize common masks used by interrupt and NAPI paths.

## Control Flow

The file has no runtime control flow. It shapes control flow in the implementation by encoding the state-machine inputs and outputs for reset, link, interrupt, DMA, RX, TX, VLAN, checksum, RSS, WOL, and PHY operations. Typical consumers read and write `REG_*` addresses with `MAC_CTRL_*`, `RXQ_CTRL_*`, `TXQ_CTRL_*`, `DMA_CTRL_*`, and `ISR_*` masks to move the device from reset to configured operation.

The declaration set implies several driver phases: reset/init, PHY setup and autonegotiation, MAC address load, descriptor/DMA programming, interrupt enable/acknowledgement, receive/transmit event handling, power saving, and resume/WOL setup.

## Dependencies

The header directly includes `<linux/types.h>` and `<linux/mii.h>`. It depends on kernel definitions for integer types, MII constants, Ethernet speed/duplex conventions, and the implementation-provided `atl1e_adapter` and `atl1e_hw` structures. It also assumes MMIO helper macros and descriptor structs are defined by companion driver headers included by implementation files.

## Integration Points

`atl1e_main.c` uses these definitions to configure MAC control, descriptor base addresses, RX pages, TX/RX queues, DMA, timers, WOL, interrupt masks, and PHY status. Hardware implementation code, declared here but not included in this assigned file, supplies the reset, EEPROM, PHY, MAC-address, and autonegotiation routines.

The netdev feature paths integrate through bits such as `MAC_CTRL_RMV_VLAN`, `MAC_CTRL_DBG`, `MAC_CTRL_PROMIS_EN`, and `MAC_CTRL_MC_ALL_EN`. Power-management paths integrate through `REG_WOL_CTRL`, `WOL_*`, `REG_PCIE_PHYMISC`, and GPHY power-control definitions.

## Risks

The file is register-map critical: incorrect constants can produce silent hardware malfunction, DMA corruption, interrupt loss, or broken power management. Several fields are tightly coupled to hardware revision behavior, so changes require datasheet-level validation. Shared high-address DMA registers and fixed bit shifts make 64-bit DMA and descriptor alignment especially sensitive.

Some comments and names carry historical typos or ambiguous descriptions, which increases maintenance risk when matching code to hardware documentation. Because the header exposes broad masks used in interrupt handling, changing a mask can alter whether events are acknowledged, deferred to NAPI, or escalated to reset.

## Test and Build Signals

Build signals are compile-time: consumers must resolve all register names, masks, function prototypes, and struct forward declarations. Runtime test signals include successful probe, reset, link negotiation, stable RX/TX under NAPI, correct multicast/VLAN/checksum behavior, valid WOL suspend/resume, and absence of DMA/PHY linkdown reset storms. Hardware-in-loop testing is required for meaningful validation because most definitions are only exercised through MMIO side effects.
