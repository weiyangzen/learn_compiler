# Research: sources/linux/drivers/phy/samsung/phy-samsung-usb2.c

## Purpose
This file implements the common Samsung S5P/Exynos USB 1.1/2.0 generic PHY provider. It is the central platform driver that binds compatible-specific `samsung_usb2_phy_config` tables, creates one generic PHY object per hardware PHY instance, and delegates low-level power sequencing to SoC-specific callbacks declared in `phy-samsung-usb2.h`.

## Important APIs/Data Structures
The key runtime object is `struct samsung_usb2_phy_driver`, which owns shared registers, clocks, optional VBUS supply, regmaps, lock, and the flexible `instances[]` array. `struct samsung_usb2_phy_instance` is attached as per-PHY drvdata. The public PHY API is `samsung_usb2_phy_ops` with `.power_on` and `.power_off`; `samsung_usb2_phy_xlate()` maps the phandle cell index to an instance.

## Control Flow
Probe requires device tree, matches SoC data, maps the PHY register resource, obtains PMU and optional SYSREG syscon regmaps, acquires `phy` and `ref` clocks, computes the reference-clock register value when supported, and optionally acquires VBUS. It then creates each PHY, sets bus width to 8, registers the provider, and relies on consumers to call power ops. Power-on enables VBUS, clocks, then invokes the per-instance callback under a spinlock; errors unwind in reverse order.

## Dependencies
The driver depends on the Linux generic PHY, platform device, clk, regulator, regmap/syscon, OF match, and spinlock APIs. The SoC-specific configuration data comes from other Samsung PHY implementation files enabled by `CONFIG_PHY_EXYNOS*` or `CONFIG_PHY_S5PV210_USB2`.

## Integration Points
Device tree compatibles choose the SoC configuration table. The `samsung,pmureg-phandle` and, for mode-switching SoCs, `samsung,sysreg-phandle` properties connect this driver to system registers. Downstream USB host/device controllers obtain individual PHYs by phandle index.

## Risks
The xlate path assumes the phandle argument is present and uses `args->args[0]`; malformed DT with too few cells would be unsafe outside normal binding validation. Shared register updates rely on SoC callbacks honoring the driver lock. Optional VBUS is treated as absent for non-defer errors, so board supply misdescription may surface only as runtime power issues.

## Test/Build Signals
Build coverage comes from enabling the matching Samsung PHY Kconfig options and this common object. Runtime signals include probe errors for missing syscon/clocks, successful PHY provider registration, and consumer-driven `.power_on/.power_off` sequencing with balanced clk/regulator operations.
