# Research: sources/linux/drivers/thermal/mediatek/Makefile

## Purpose
`mediatek/Makefile` maps MediaTek thermal Kconfig symbols to build objects.

## Important APIs and Data Structures
The Makefile has two object rules: `obj-$(CONFIG_MTK_SOC_THERMAL) += auxadc_thermal.o` and `obj-$(CONFIG_MTK_LVTS_THERMAL) += lvts_thermal.o`.

## Control Flow
Kbuild expands each `obj-*` assignment based on the resolved configuration. Built-in symbols place the object into the built-in thermal subtree; module symbols build loadable modules.

## Dependencies
This file depends on the local Kconfig symbols declared in `mediatek/Kconfig` and on the source files existing in the same directory.

## Integration Points
The top-level thermal drivers Makefile descends into the MediaTek directory when selected. These object names are the build entry points for the AUXADC and LVTS platform drivers.

## Risks
There is no composite object or shared support library, so common code cannot be shared without changing this file. Symbol/file mismatches would silently omit a driver or produce a Kbuild error.

## Test and Build Signals
Build with `CONFIG_MTK_SOC_THERMAL` to verify `auxadc_thermal.o` compilation, and with `CONFIG_MTK_LVTS_THERMAL` to verify `lvts_thermal.o`. Module builds should produce corresponding `.ko` files when the options are set to `m`.
