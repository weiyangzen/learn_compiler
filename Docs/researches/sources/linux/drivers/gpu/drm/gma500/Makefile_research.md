# Research: sources/linux/drivers/gpu/drm/gma500/Makefile

## Purpose
This Makefile defines the object composition for the GMA500 DRM driver module.

## Important APIs/Data Structures
The central build object is `gma500_gfx-y`, listing shared driver files, Cedarview files, Oaktrail files, Poulsbo files, MMU, power, I2C, IRQ, framebuffer, GEM, GTT, and BIOS parser objects. Conditional additions are `opregion.o` under `CONFIG_ACPI` and `fbdev.o` under `CONFIG_DRM_FBDEV_EMULATION`. `obj-$(CONFIG_DRM_GMA500)` emits `gma500_gfx.o`.

## Control Flow
There is no runtime flow. Kbuild aggregates the listed objects into the driver based on configuration symbols.

## Dependencies
Depends on the Kconfig symbol `DRM_GMA500` and optional config symbols for ACPI and fbdev emulation. The object list assumes internal symbols are shared across chipset-specific and common files.

## Integration Points
This file is the build integration point for all listed gma500 sources in this work item. It ensures Cedarview output code, GEM/GTT memory code, display helpers, and BIOS parser are linked into one driver.

## Risks
Because many chipset families are always linked into `gma500_gfx-y`, build breakage in any object affects all GMA500 configurations. Conditional `fbdev.o` means fbdev symbols must only be referenced through config-safe DRM hooks.

## Test/Build Signals
Build signals are successful module and built-in builds for `CONFIG_DRM_GMA500`, plus variant builds with `CONFIG_ACPI` and `CONFIG_DRM_FBDEV_EMULATION` toggled.
