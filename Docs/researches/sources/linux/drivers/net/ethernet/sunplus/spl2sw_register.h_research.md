# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_register.h

## Purpose
This header defines Sunplus L2 switch/MAC register offsets used by the driver for interrupts, address tables, VLANs, ports, PHY control, descriptor bases, and CPU-port DMA triggers.

## Important APIs/Data Structures
There are no functions or structures. The important API surface is the set of `L2SW_*` offset macros, including interrupt status/mask registers, CPU/port control registers, MAC address table registers, PHY control registers, force-mode register, CPU TX trigger, and descriptor base/current pointer registers.

## Control Flow
No executable flow exists. Runtime control flow in MAC, MDIO, interrupt, and TX/RX paths is expressed as `readl()`/`writel()` against these offsets from `comm->l2sw_reg_base`.

## Dependencies
It has no direct kernel include dependencies beyond standard macro preprocessing. Correct use depends on a valid MMIO base from platform resource mapping.

## Integration Points
`spl2sw_mac.c` uses most switch configuration and descriptor-base offsets. `spl2sw_int.c` uses interrupt offsets. `spl2sw_mdio.c` uses PHY and force-mode offsets. `spl2sw_driver.c` triggers TX through `L2SW_CPU_TX_TRIG`.

## Risks
Register offsets are hardware ABI. Any mismatch with the SP7021 register map can lead to writes to unintended hardware registers. The file does not encode register width or access ordering, so callers must manage barriers and hardware sequencing.

## Test/Build Signals
Build only verifies macro names. Runtime validation requires successful probe, descriptor DMA operation, interrupts, MDIO access, VLAN/port forwarding, and link operation on real hardware.
