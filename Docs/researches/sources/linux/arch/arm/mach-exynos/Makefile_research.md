# Research: sources/linux/arch/arm/mach-exynos/Makefile

## Purpose
This Makefile selects which `mach-exynos` objects Kbuild should compile for the configured kernel image.

## Important APIs/Data Structures
Primary build mappings: `obj-$(CONFIG_ARCH_EXYNOS)` -> `+= exynos.o exynos-smc.o firmware.o`, `obj-$(CONFIG_EXYNOS_CPU_SUSPEND)` -> `+= pm.o sleep.o`, `obj-$(CONFIG_PM_SLEEP)` -> `+= suspend.o`, `obj-$(CONFIG_SMP)` -> `+= platsmp.o headsmp.o`, `obj-$(CONFIG_EXYNOS_MCPM)` -> `+= mcpm-exynos.o`, `CFLAGS_mcpm-exynos.o		+=` -> `-march=armv7-a`.
There are no runtime APIs here; the interface is the object list presented to Kbuild.

## Control Flow
Build flow is conditional: when `obj-$(CONFIG_ARCH_EXYNOS)` is active, Kbuild adds `+= exynos.o exynos-smc.o firmware.o`; when `obj-$(CONFIG_EXYNOS_CPU_SUSPEND)` is active, Kbuild adds `+= pm.o sleep.o`; when `obj-$(CONFIG_PM_SLEEP)` is active, Kbuild adds `+= suspend.o`; when `obj-$(CONFIG_SMP)` is active, Kbuild adds `+= platsmp.o headsmp.o`. This controls whether the machine objects participate in the final image.

## Dependencies
Build dependencies come from the Kbuild symbols referenced on the left-hand side of object assignments and any conditional blocks in the file.

## Integration Points
Its integration point is Kbuild object selection, which determines which board, SMP, PM, or helper objects are linked into the architecture image.

## Risks
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Incorrect object-condition wiring can hide required code behind the wrong config symbol or pull unsupported combinations into the image.

## Test/Build Signals
Build signal: Kbuild compiles the object mappings declared here when the corresponding config symbols resolve to `y` or `m`.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
