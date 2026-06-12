# Research: sources/linux/drivers/media/cec/platform/s5p/Makefile

## Purpose
This Makefile connects the Samsung S5P/Exynos CEC platform driver objects to the kernel build.

## Important APIs/Data Structures
It defines one composite object, `s5p-cec-y`, made from `s5p_cec.o` and `exynos_hdmi_cecctrl.o`. The module target `obj-$(CONFIG_CEC_S5P)` emits `s5p-cec.o` when the configuration symbol is enabled.

## Control Flow
There is no runtime control flow. At build time, Kbuild first collects the constituent object files into `s5p-cec.o`, then links that object into the kernel or module according to `CONFIG_CEC_S5P`.

## Dependencies
The Makefile depends on the Kbuild composite-object convention and on `CONFIG_CEC_S5P` being selected by the CEC platform Kconfig hierarchy. It assumes both listed C sources are present in the same directory.

## Integration Points
It integrates `s5p_cec.c` as the platform/CEC framework-facing driver and `exynos_hdmi_cecctrl.c` as the register helper implementation behind the exported header prototypes.

## Risks
If one constituent object is omitted, the driver would either miss probe/module entry points or fail to resolve helper symbols. Renaming either source requires updating this file.

## Test/Build Signals
The signal is `make`/Kbuild successfully producing `s5p-cec.o` when `CONFIG_CEC_S5P=y` or `m`, with no unresolved symbols between `s5p_cec.o` and `exynos_hdmi_cecctrl.o`.
