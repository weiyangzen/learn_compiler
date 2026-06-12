# Research: sources/linux/drivers/net/ethernet/atheros/atl1c/atl1c_hw.h

## Purpose

`atl1c_hw.h` is the hardware register, bitfield, device-ID, and helper-prototype header for the `atl1c` driver. It defines the register offsets and bit meanings used to program PCIe capabilities, EEPROM/TWSI/OTP, power management, master reset, GPHY, MDIO, SerDes, MAC, WOL, SRAM partitioning, descriptor queues, DMA, interrupts, statistics, clock gating, MT variant registers, and PHY debug/extension registers.

It complements `atl1c.h`: `atl1c_hw.h` gives the raw hardware vocabulary and helper prototypes, while `atl1c.h` defines descriptors, rings, and adapter state.

## Important APIs/Data Structures

This file declares the hardware helper API implemented in `atl1c_hw.c`, including MAC address, PHY reset/init/access, EEPROM, multicast hash, link status, speed/duplex, autonegotiation, power saving, MDIO polling, debug/ext PHY access, and post-link-change tuning.

It defines no large structs, but it provides critical macros:

- Field helpers: `FIELD_GETX`, `FIELD_SETX`, and `FIELDX`.
- PCI/device IDs: `PCI_DEVICE_ID_ATTANSIC_L2C`, `PCI_DEVICE_ID_ATTANSIC_L1C`, `PCI_DEVICE_ID_ATHEROS_L2C_B`, `PCI_DEVICE_ID_ATHEROS_L2C_B2`, `PCI_DEVICE_ID_ATHEROS_L1D`, `PCI_DEVICE_ID_ATHEROS_L1D_2_0`, and revision constants.
- Register groups: `REG_DEVICE_CAP`, `REG_LINK_CTRL`, `REG_TWSI_CTRL`, `REG_EEPROM_CTRL`, `REG_PM_CTRL`, `REG_MASTER_CTRL`, `REG_GPHY_CTRL`, `REG_MDIO_CTRL`, `REG_MDIO_EXTN`, `REG_SERDES`, `REG_LPI_CTRL`, `REG_MAC_CTRL`, descriptor base/ring registers, queue control registers, `REG_DMA_CTRL`, mailbox registers, `REG_ISR`, `REG_IMR`, MIB ranges, clock gating, and MT registers.
- Composite masks/defaults: `GPHY_CTRL_CLS`, `TXQ_CFGV`, `L1C_TXQ_CFGV`, `L2CB_TXQ_CFGV`, `IMR_NORMAL_MASK`, `ISR_TX_PKT`, `ISR_RX_PKT`, `ISR_OVER`, `ISR_ERROR`, and `CLK_GATING_EN_ALL`.
- PHY definitions: MII status/control registers, advertisement defaults, speed/duplex bits, interrupt bits, cable diagnostic bits, debug-port addresses, analog defaults, legacy power-save defaults, EEE advertisement bits, and extension device/register addresses.

## Control Flow

The header has no runtime control flow, but it defines the constants used in the driver's hardware control sequences:

- PCIe reset and ASPM flow uses `REG_LINK_CTRL`, `REG_PM_CTRL`, `REG_PCIE_PHYMISC*`, `REG_MASTER_CTRL`, and related masks.
- Probe/reset flow uses `REG_MASTER_CTRL`, `REG_IDLE_STATUS`, `REG_GPHY_CTRL`, and timeout constants.
- PHY flow uses `REG_MDIO_CTRL`, `REG_MDIO_EXTN`, MII constants, debug-port constants, and EEE extension registers.
- MAC configuration flow uses `REG_MAC_CTRL`, `REG_MTU`, `REG_IRQ_MODRT_TIMER_INIT`, `REG_SMB_STAT_TIMER`, descriptor base registers, queue control registers, and DMA control fields.
- Runtime interrupt flow uses `REG_ISR`, `REG_IMR`, grouped ISR masks, and mailbox/producer-consumer registers.
- Statistics flow scans from `REG_MAC_RX_STATUS_BIN` to `REG_MAC_RX_STATUS_END` and from `REG_MAC_TX_STATUS_BIN` to `REG_MAC_TX_STATUS_END`.

## Dependencies

The header includes Linux types and MII constants. It assumes `BIT()` and standard integer types are available through kernel headers. It forward-declares `struct atl1c_adapter` and `struct atl1c_hw`, so it can declare helper prototypes without depending on full adapter definitions.

The constants depend directly on the ATL1C/L1D/L2C hardware register layout. Several values are annotated by chip variant, such as L2CB1 PCIe/PM settings, L1D PM timers, L2CB/L1D PHY debug defaults, and MT variant registers.

## Integration Points

`atl1c_hw.c` implements the declared helper functions and uses most PHY, EEPROM, MDIO, MAC-address, and power constants. `atl1c_main.c` uses descriptor, DMA, interrupt, MAC, queue, ASPM, PCIe, SRAM, MT, and statistics constants. `atl1c_ethtool.c` uses register offsets for diagnostics and PHY constants for register dump endings.

The register definitions are also the glue between software ring structures in `atl1c.h` and hardware queue ownership: base address registers, ring sizes, producer/consumer mailbox registers, and interrupt bits must match the descriptor layout.

## Risks

This file is high-impact because incorrect constants can compile cleanly while breaking hardware at runtime. Risks include wrong bit shifts in field helpers, wrong queue register addresses for multi-queue MT paths, incorrect interrupt grouping causing lost or unmasked interrupts, and invalid DMA or descriptor ring sizes.

Power and PHY definitions are especially fragile. `REG_PM_CTRL`, GPHY reset/power bits, SerDes slowdown, hibernate, EEE, and debug-port defaults all affect link stability and suspend/resume behavior.

The header mixes constants for several NIC families and revisions. Implementation code must guard variant-specific values correctly. Reusing an L2CB or L1D value on a different device can cause undefined hardware behavior.

## Test/Build Signals

Build validation is broad: all `atl1c` source files must compile with these constants and prototypes. Runtime validation should exercise probe/reset, link negotiation, NAPI RX/TX, interrupt masking/unmasking, stats reads, ethtool register dumps, suspend/resume, and WOL.

Hardware coverage should include each supported PCI device ID and at least one MT variant because register and queue paths differ. Stress tests should include link flaps, high RX/TX traffic, checksum/TSO/VLAN offloads, and low-power transitions.
