# Research: sources/linux/drivers/phy/samsung/Makefile

## Purpose
This Makefile maps Samsung PHY Kconfig symbols to build artifacts and aggregates multi-file families for UFS and USB2 support.

## Important APIs and Data Structures
The key build targets are standalone objects such as `phy-exynos-dp-video.o`, `phy-exynos-mipi-video.o`, `phy-exynos-pcie.o`, `phy-exynos5-usbdrd.o`, and `phy-exynos5250-sata.o`. Aggregate objects are `phy-exynos-ufs.o` and `phy-exynos-usb2.o`, each composed from common core code plus SoC data files.

## Control Flow
Kbuild expands `obj-$(CONFIG_...)` lines for selected drivers. `PHY_SAMSUNG_UFS` always includes the Samsung UFS core and every listed UFS SoC data file. `PHY_SAMSUNG_USB2` includes the common USB2 core and conditionally appends Exynos4210, Exynos4x12, Exynos5250, and S5PV210 support based on SoC-specific symbols.

## Dependencies
This file depends on Kconfig symbols defined in the same directory. It assumes referenced source files export the drvdata/config symbols used by their aggregate cores.

## Integration Points
The aggregate UFS object ties `phy-samsung-ufs.c` to `phy-gs101-ufs.c`, `phy-exynos7-ufs.c`, `phy-exynosautov9-ufs.c`, `phy-exynosautov920-ufs.c`, and `phy-fsd-ufs.c`. The aggregate USB2 object ties common USB2 code to the SoC-specific USB2 configuration shards listed here.

## Risks
Missing an SoC data object from an aggregate target would make an OF compatible reference unresolved or unsupported at runtime. Adding a new Kconfig symbol without a matching object line, or vice versa, can cause link failures or unreachable code.

## Test and Build Signals
Build signals are successful modular and built-in builds for each selected symbol, especially `PHY_SAMSUNG_UFS` and `PHY_SAMSUNG_USB2` because they rely on multi-object aggregation.
