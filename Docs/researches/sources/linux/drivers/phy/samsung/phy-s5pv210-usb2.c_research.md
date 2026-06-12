# Research: sources/linux/drivers/phy/samsung/phy-s5pv210-usb2.c

## Purpose
This file supplies S5PV210 USB2 PHY configuration for the Samsung USB2 aggregate driver. It covers device and host PHY instances.

## Important APIs and Data Structures
`enum s5pv210_phy_id` identifies device and host PHYs. `s5pv210_rate_to_clk()` maps 12, 24, and 48 MHz reference clocks. `s5pv210_phys[]` provides labels and callbacks, and exported `s5pv210_usb2_phy_config` binds those callbacks to the common USB2 core.

## Control Flow
Power-on clears PMU isolation for the selected PHY and calls `s5pv210_phy_pwr()` to write the reference clock, clear power-down bits, pulse reset bits, and delay for reset completion. Power-off powers the PHY down and then re-enables PMU isolation.

## Dependencies
The file depends on the Samsung USB2 internal interface, MMIO access, and reset delays. PMU isolation is updated through the common driver's `reg_pmu` regmap.

## Integration Points
It is conditionally linked into `phy-exynos-usb2.o` when `CONFIG_PHY_S5PV210_USB2` is enabled. The Kconfig option is user-visible for S5PV210 support.

## Risks
Only three reference clock rates are accepted. Device and host share one PMU isolation register with different bits, so wrong IDs or masks affect the other PHY. Reset ordering is simple but hardware-specific.

## Test and Build Signals
Build signal is `CONFIG_PHY_S5PV210_USB2`. Runtime signals are successful USB device and host operation, correct PMU isolation toggling at `0x680c`, and stable repeated power cycles.
