# Research: sources/linux/drivers/phy/samsung/phy-exynos4x12-usb2.c

## Purpose
This file supplies Exynos3250 and Exynos4x12 USB2 PHY configuration for the Samsung USB2 aggregate driver. It supports device, host, HSIC0, and HSIC1 paths, with special handling for shared host/device resources and mode switching.

## Important APIs and Data Structures
`enum exynos4x12_phy_id` names PHY instances. `exynos4x12_rate_to_clk()` maps 9.6, 10, 12, 19.2, 20, 24, and 50 MHz reference clocks. `exynos4x12_phys[]` stores per-instance labels and callbacks. Exported configs are `exynos3250_usb2_phy_config` and `exynos4x12_usb2_phy_config`.

## Control Flow
The common USB2 core invokes `exynos4x12_power_on()` and `exynos4x12_power_off()`. External and internal counters avoid shutting down shared blocks while dependent PHYs are active. Host and HSIC power-on paths also power the device and/or host companion instance as needed. Mode-switch register writes select host or device operation on SoCs that support it.

## Dependencies
The file depends on the Samsung USB2 internal interface, MMIO access, regmap access to PMU/system registers, and reset timing delays. Exynos3250 uses `has_refclk_sel`; Exynos4x12 uses `has_mode_switch`.

## Integration Points
It is included in `phy-exynos-usb2.o` under `CONFIG_PHY_EXYNOS4X12_USB2`. The exported configs are selected by the common Samsung USB2 core based on compatible data in files outside this subset.

## Risks
Reference counts must remain balanced; underflow or mismatched calls can power down shared device/host blocks too early. The file notes that some reset bit values differ from documentation due to hardware experiments, making register changes risky. HSIC1 uses host-link bit programming that must be validated on real boards.

## Test and Build Signals
Build signal is `CONFIG_PHY_EXYNOS4X12_USB2`. Runtime signals include working role switching, host plus HSIC operation with shared counters, and stable behavior across repeated generic PHY power cycles.
