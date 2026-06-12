# Research: sources/linux/drivers/phy/samsung/phy-exynos4210-usb2.c

## Purpose
This file supplies Exynos4210-specific USB 1.1/2.0 PHY configuration for the Samsung USB2 aggregate driver. It covers device, host, HSIC0, and HSIC1 PHY instances.

## Important APIs and Data Structures
The file defines register bit masks for power, clock, reset, PMU isolation, and mode switch fields. `enum exynos4210_phy_id` names the four PHYs. `exynos4210_rate_to_clk()` maps 12, 24, and 48 MHz reference clocks. `exynos4210_phys[]` and exported `exynos4210_usb2_phy_config` provide labels and power callbacks to the common Samsung USB2 core.

## Control Flow
The common USB2 core calls the exported config's callbacks. Power-on runs `exynos4210_phy_pwr()` to program clock selection, clear power-down bits, pulse reset bits, then `exynos4210_isol()` to disable PMU isolation for device or host PHYs. Power-off reverses the order by enabling isolation and setting the power-down bits.

## Dependencies
This file depends on the Samsung USB2 internal interface declared by `phy-samsung-usb2.h`, MMIO register access, regmap access for PMU isolation, and microsecond delays for reset timing.

## Integration Points
It is linked into `phy-exynos-usb2.o` when `CONFIG_PHY_EXYNOS4210_USB2` is enabled. The common driver uses `exynos4210_usb2_phy_config` to instantiate generic PHYs for device, host, and HSIC consumers.

## Risks
Clock rates outside the supported set return `-EINVAL`. Reset-bit definitions are tightly coupled to Exynos4210 hardware. PMU isolation is only handled for device and host IDs; HSIC paths depend on the host power/reset programming.

## Test and Build Signals
Build signal is inclusion through `CONFIG_PHY_SAMSUNG_USB2` plus `CONFIG_PHY_EXYNOS4210_USB2`. Runtime signals are successful USB device/host/HSIC power cycling and correct reset timing after the 10 us and 80 us delays.
