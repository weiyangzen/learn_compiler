# Research: sources/linux/drivers/media/platform/samsung/exynos-gsc/Makefile

## Purpose

This Makefile describes how the Exynos G-Scaler driver is linked. It combines core, mem2mem, and hardware-register object files into one `exynos-gsc.o` driver object gated by `CONFIG_VIDEO_SAMSUNG_EXYNOS_GSC`.

## Important APIs/Data Structures

- `exynos-gsc-objs := gsc-core.o gsc-m2m.o gsc-regs.o` defines the composite object contents.
- `obj-$(CONFIG_VIDEO_SAMSUNG_EXYNOS_GSC) += exynos-gsc.o` connects the composite object to the Kconfig symbol.

## Control Flow

When the config symbol is enabled, kbuild compiles the three component objects and links them into `exynos-gsc.o`. If the symbol is module-enabled, the composite object becomes the module payload.

## Dependencies

The Makefile depends on the Kconfig symbol in the same directory and on the presence of `gsc-core.c`, `gsc-m2m.c`, and `gsc-regs.c`. It assumes exported functions and declarations in `gsc-core.h` connect those files.

## Integration Points

`gsc-core.o` provides platform probe, format helpers, controls, IRQ, and PM. `gsc-m2m.o` provides V4L2 mem2mem device operations. `gsc-regs.o` provides hardware register programming helpers. This Makefile is reached because the parent Samsung Makefile descends into `exynos-gsc/`.

## Risks

Dropping any object from the composite can produce unresolved symbols or a driver that probes but cannot run jobs. Adding new source files requires updating this object list or the code will not link.

## Test/Build Signals

The primary signal is successful compilation and linkage of `exynos-gsc.o` for built-in and module configurations. Link errors usually indicate mismatches among functions declared in `gsc-core.h` and implemented by the component files.
