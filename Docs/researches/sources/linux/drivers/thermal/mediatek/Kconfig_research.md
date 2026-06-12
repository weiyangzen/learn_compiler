# Research: sources/linux/drivers/thermal/mediatek/Kconfig

## Purpose
`mediatek/Kconfig` defines the MediaTek thermal driver configuration menu. It groups classic AUXADC thermal support, LVTS thermal support, and optional LVTS debugfs behind a common `MTK_THERMAL` gate.

## Important APIs and Data Structures
The file declares `CONFIG_MTK_THERMAL`, `CONFIG_MTK_SOC_THERMAL`, `CONFIG_MTK_LVTS_THERMAL`, and `CONFIG_MTK_LVTS_THERMAL_DEBUGFS`. These symbols are consumed by the local Makefile and conditional compilation in `lvts_thermal.c`.

## Control Flow
Kconfig evaluation first exposes `MTK_THERMAL` when `THERMAL_OF` is available. Inside that menu, `MTK_SOC_THERMAL` and `MTK_LVTS_THERMAL` require `HAS_IOMEM`, while `MTK_LVTS_THERMAL_DEBUGFS` requires both LVTS and `DEBUG_FS`.

## Dependencies
The configuration depends on the thermal OF framework, MMIO capability, and debugfs for the optional LVTS debug register view.

## Integration Points
The top-level thermal Kconfig includes this file to make MediaTek thermal options selectable. The selected symbols drive `mediatek/Makefile`, which builds `auxadc_thermal.o` and `lvts_thermal.o`.

## Risks
`MTK_THERMAL` being only a menu gate means enabling it alone does not build a driver. Missing `THERMAL_OF` hides all MediaTek options. The help text distinguishes sensor reporting and mitigation but the actual cooling/trip behavior depends on the individual thermal-zone DT entries.

## Test and Build Signals
Build signals are Kconfig visibility and object selection: `CONFIG_MTK_SOC_THERMAL=m/y` should build `auxadc_thermal.o`, and `CONFIG_MTK_LVTS_THERMAL=m/y` should build `lvts_thermal.o`. `CONFIG_MTK_LVTS_THERMAL_DEBUGFS=y` should expose the LVTS debugfs code paths when debugfs is enabled.
