# Research: sources/linux/drivers/phy/broadcom/phy-bcm-cygnus-pcie.c

## Purpose
This driver controls up to two Broadcom Cygnus PCIe PHYs by toggling per-PHY IDDQ bits in a shared PCIe configuration register.

## Important APIs/Data Structures
`enum cygnus_pcie_phy_id` identifies PCIe0 and PCIe1. `struct cygnus_pcie_phy_core` stores the shared MMIO base, mutex, device, and two PHY entries. `struct cygnus_pcie_phy` stores per-PHY id, core pointer, and generic PHY handle. The PHY ops implement `.power_on` and `.power_off`.

## Control Flow
Probe requires child nodes, maps the register resource, initializes the mutex, iterates available children, reads each child `reg` id, rejects invalid or duplicate ids, creates a PHY per child, and registers `of_phy_simple_xlate`. Power-on/off calls `cygnus_pcie_power_config()`, which locks the core mutex, selects the right IDDQ bit shift, clears it to enable with a 50 ms stabilization delay, or sets it to disable.

## Dependencies
The driver depends on OF child nodes, generic PHY, platform MMIO mapping, mutexes, and raw `readl/writel`.

## Integration Points
The compatible string is `brcm,cygnus-pcie-phy`. Each child node represents one PCIe PHY and is consumed by PCIe controller nodes through generic PHY phandles.

## Risks
The shared register requires mutex protection; bypassing the driver could race bit updates. Child `reg` errors are fatal. The 50 ms delay is fixed and may affect resume/boot timing.

## Test/Build Signals
Runtime signals include successful registration count, PCIe link training on enabled child PHYs, and IDDQ bit toggling visible in the PCIe config register.
