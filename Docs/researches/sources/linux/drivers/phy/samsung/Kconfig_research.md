# Research: sources/linux/drivers/phy/samsung/Kconfig

## Purpose
This file defines the Kconfig surface for Samsung PHY drivers, covering Exynos DisplayPort, MIPI video, PCIe, UFS, USB2, USB DRD, and Exynos5250 SATA PHY support.

## Important APIs and Data Structures
The important units are Kconfig symbols: `PHY_EXYNOS_DP_VIDEO`, `PHY_EXYNOS_MIPI_VIDEO`, `PHY_EXYNOS_PCIE`, `PHY_SAMSUNG_UFS`, `PHY_SAMSUNG_USB2`, SoC-specific USB2 booleans, `PHY_EXYNOS5_USBDRD`, and `PHY_EXYNOS5250_SATA`. These symbols select shared kernel facilities such as `GENERIC_PHY` and, where needed, `MFD_SYSCON`, `I2C`, and `I2C_S3C2410`.

## Control Flow
Kconfig evaluation exposes tristate or bool options based on architecture and test-build constraints. Generic families are selected first, then SoC-specific USB2 options default on for matching CPU/SOC symbols. Defaults favor enabling platform PHY support on Samsung architectures while allowing `COMPILE_TEST` for broader build coverage.

## Dependencies
The symbols depend on architecture gates such as `ARCH_EXYNOS`, `ARCH_S5PV210`, and `SOC_EXYNOS5250`, plus feature gates including `OF`, `HAS_IOMEM`, `USB_DWC3_EXYNOS`, USB host/gadget controller symbols, and Type-C availability for USB DRD.

## Integration Points
The symbols feed the Samsung PHY Makefile and determine which object files are built. They also encode build-time relationships with USB, PCIe, display, UFS, SATA, syscon, and I2C subsystems.

## Risks
Incorrect dependencies can hide drivers from valid platforms or expose them without required infrastructure. The USB2 SoC booleans are not user-visible except `PHY_S5PV210_USB2`, so bad defaults can silently omit SoC support from the aggregate USB2 object.

## Test and Build Signals
Useful signals are `allyesconfig`, platform defconfig, and `COMPILE_TEST` builds across the listed symbols. Dependency validation should confirm that each enabled symbol has its selected generic PHY/syscon/I2C prerequisites available.
