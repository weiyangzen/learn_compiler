# Research: sources/linux/drivers/leds/rgb/Makefile

## Purpose
This Makefile connects RGB/multicolor LED Kconfig symbols to compiled object files.

## Important APIs/Data Structures
The file uses standard kernel `obj-$(CONFIG_...) += file.o` assignments. It maps seven config symbols to driver objects: group multicolor, KTD202x, LP5812, NCP5623, PWM multicolor, QCOM LPG, and MT6370 RGB.

## Control Flow
There is no runtime control flow. During the kernel build, Kbuild includes each object when its config symbol is `y` or builds it as a module when the symbol is `m`.

## Dependencies
Dependencies are declared in Kconfig, not in this Makefile. This file depends on Kbuild conventions and the object filenames matching source files in the directory.

## Integration Points
It is the build linkage between `drivers/leds/rgb/Kconfig` and the C implementations in the same directory.

## Risks
If a symbol or filename diverges from Kconfig or source names, the selected driver will not build. There is no grouping object or composite module logic, so each line must stay synchronized independently.

## Test/Build Signals
Build validation is selecting each RGB LED config as `m` and confirming the expected `.ko` target is produced, then selecting as `y` and confirming built-in linkage.
