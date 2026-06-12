# Research: sources/linux/drivers/phy/ti/phy-omap-control.c

## Purpose
This file implements the OMAP control-module PHY helper driver. It owns small control-module register windows and exports helper functions used by other TI PHY drivers to power PHYs, configure PCIe PCS delay, and update OTGHS mailbox/session status.

## Important APIs and Data Structures
The exported APIs are `omap_control_pcie_pcs()`, `omap_control_phy_power()`, and `omap_control_usb_set_mode()`. The device state is `struct omap_control_phy` from `linux/phy/omap_control_phy.h`, containing the device, PHY type, mapped control registers, and optional `sys_clk`. Match data selects `OMAP_CTRL_TYPE_OTGHS`, `USB2`, `PIPE3`, `PCIE`, `DRA7USB2`, or `AM437USB2`.

## Control Flow
Probe allocates state, reads match data, maps the named `otghs_control` register for OTGHS or `power` for other types, gets `sys_clkin` for PIPE3/PCIE types, maps `pcie_pcs` for PCIe, and stores drvdata. `omap_control_phy_power()` reads the power register and updates type-specific power-down, clock command, clock-frequency, or VBUS/session-detect bits. `omap_control_usb_set_mode()` dispatches to host, device, or disconnect mailbox programming only for OTGHS. `omap_control_pcie_pcs()` writes the PCIe PCS delay field only for PCIe control PHYs.

## Dependencies
This helper depends on platform device resources, named MMIO resources, common clock framework, exported OMAP control PHY constants, and direct MMIO accessors. It registers at `subsys_initcall`, making it available early to dependent PHY drivers.

## Integration Points
`phy-omap-usb2.c` and `phy-ti-pipe3.c` can use these exported helpers when newer syscon-based control properties are absent. USB OTG controller code indirectly observes mailbox state programmed by `omap_control_usb_set_mode()`.

## Risks
The exported helpers validate device pointers and type but otherwise rely on callers passing the correct control device. PIPE3/PCIE power-on uses `sys_clk` rate in MHz and writes it into a fixed field; unexpected rates could program invalid values. Because this driver uses direct `readl/writel`, it has no regmap-level locking for shared registers.

## Test and Build Signals
Build coverage requires OMAP control PHY headers and exported symbol users. Probe must find the named resources for each compatible. Runtime signals are successful power toggles by USB2/PIPE3/PCIE callers, correct OTGHS host/device/disconnect mailbox behavior, and PCIe link stability after PCS delay programming.
