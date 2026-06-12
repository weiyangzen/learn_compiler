# Research: sources/linux/drivers/gpu/drm/nouveau/Kbuild

## Purpose

This build file defines how the Nouveau DRM driver object is assembled. It combines NVIF, NVKM, core DRM integration, memory management, modesetting, command submission, and optional platform/debug/backlight/SVM pieces into `nouveau.o`.

## Important APIs/Data Structures

- `ccflags-y` adds Nouveau include roots for top-level, NVKM, NVIF, and GSP subdirectories.
- `nouveau-y` accumulates object files that are always linked into the driver.
- `nouveau-$(CONFIG_...)` conditionally adds ACPI, debugfs, compat ioctl, LED, platform, backlight, and SVM-related objects.
- `include $(src)/nvif/Kbuild`, `include $(src)/nvkm/Kbuild`, `include $(src)/dispnv04/Kbuild`, and `include $(src)/dispnv50/Kbuild` pull in subsystem object lists.
- `obj-$(CONFIG_DRM_NOUVEAU) += nouveau.o` connects the accumulated object to Kconfig.

## Control Flow

Kbuild first sets include flags, includes NVIF and NVKM object lists, appends top-level DRM objects, appends memory-management objects, includes both display backends, appends command-submission/fence objects, and finally emits the module/built-in target based on `CONFIG_DRM_NOUVEAU`.

## Dependencies

This file depends on Linux Kbuild variable expansion and the Kconfig symbols defined in `Kconfig` and elsewhere. It also depends on nested Kbuild files in `nvif`, `nvkm`, `dispnv04`, and `dispnv50`.

## Integration Points

The `dispnv04/Kbuild` include is the integration point for the NV04 display files in this work item. Optional symbols such as `CONFIG_DRM_NOUVEAU_SVM` and `CONFIG_NOUVEAU_PLATFORM_DRIVER` control whether related source files are linked.

## Risks

Object ordering matters for built-in symbol resolution and subsystem composition. Missing a source file from `nouveau-y` can produce link failures or silently remove a feature. Include path changes can affect many subdirectories because all objects share the same `ccflags-y`.

## Test/Build Signals

The main signal is a successful kernel build with `CONFIG_DRM_NOUVEAU=y` or `m`. Configuration matrix signals include builds with and without ACPI, debugfs, compat, LED class, platform driver, backlight, and SVM enabled.
