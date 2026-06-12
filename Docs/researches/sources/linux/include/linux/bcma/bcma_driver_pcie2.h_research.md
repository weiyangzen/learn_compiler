# Research: sources/linux/include/linux/bcma/bcma_driver_pcie2.h

## Purpose
This header defines the BCMA PCIe Gen2 core interface, including register offsets, configuration constants, and driver state for newer Broadcom PCIe cores.

## Important APIs/Data Structures
The file provides `BCMA_CORE_PCIE2_*` register and bit definitions for clock/reset control, power-management state, LTR/OBFF status, interrupt status/mask registers, config and MDIO access, MSI/event queues, address translation windows, memory/ECC status, link status, strap/reset status, and miscellaneous interrupts. `struct bcma_drv_pcie2` stores the associated core and `reqsize`. Access macros wrap BCMA read/write, set, and mask operations.

## Control Flow
BCMA bus initialization detects a PCIe2 core, stores the core pointer, and implementation code uses these constants and macros to configure reset, link, interrupt, MSI, MDIO, and translation registers.

## Dependencies
It depends on BCMA device definitions, Linux types, and PCI-related configuration from the broader BCMA subsystem.

## Integration Points
Broadcom Northstar-style SoCs, PCIe root complex/device support, address translation setup, and PCI host integration use these definitions.

## Risks
Risks include confusing PCI and PCIe2 core register maps, applying Gen1 workarounds to Gen2 hardware, programming translation windows incorrectly, and incorrect setup ordering before PCI enumeration.

## Test/Build Signals
Signals include PCIe2 core detection, link training, valid config-space access, and builds for SoC and PCI host configurations.
