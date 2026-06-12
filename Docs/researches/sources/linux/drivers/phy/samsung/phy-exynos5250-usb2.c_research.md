# Research: sources/linux/drivers/phy/samsung/phy-exynos5250-usb2.c

## Purpose
This file supplies Exynos5250 and Exynos5420 USB2 PHY configuration for the Samsung USB2 aggregate driver. It covers OTG device, host, and HSIC PHY programming.

## Important APIs and Data Structures
It defines Exynos5250 register fields for host PHY, HSIC, EHCI/OHCI, OTG, PMU isolation, and mode switching. `exynos5250_rate_to_clk()` maps reference clock rates. `exynos5250_phys[]` and `exynos5420_phys[]` provide per-instance callback tables, exported through `exynos5250_usb2_phy_config` and `exynos5420_usb2_phy_config`.

## Control Flow
`exynos5250_power_on()` selects device or host/HSIC setup. Device mode writes the mode switch, configures OTG clock/reset/refclock fields, delays, then releases resets. Host and HSIC paths configure host PHY, OTG companion fields, HSIC control registers, EHCI burst behavior, and OHCI settings. `exynos5250_isol()` disables PMU isolation after setup. Power-off enables isolation and sets suspend/sleep/SIDDQ/reset bits according to the instance.

## Dependencies
The file depends on the Samsung USB2 internal interface, MMIO access, regmap PMU/system access, and delay timing.

## Integration Points
It is included in the aggregate USB2 object under `CONFIG_PHY_EXYNOS5250_USB2`. Exynos5250 exposes device, host, HSIC0, and HSIC1; Exynos5420 exposes host and one HSIC entry.

## Risks
The isolation offset differs between Exynos5250 and Exynos5420 host paths. The host path programs both host and OTG registers, so role interactions are sensitive. Some EHCI/OHCI values are inherited from old driver behavior and should be treated as hardware magic.

## Test and Build Signals
Build signal is `CONFIG_PHY_EXYNOS5250_USB2`. Runtime signals include stable USB device mode, EHCI/OHCI host operation, HSIC link operation, and correct PMU isolation behavior on both Exynos5250 and Exynos5420.
