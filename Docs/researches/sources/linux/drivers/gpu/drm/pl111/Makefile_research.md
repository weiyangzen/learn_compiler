# Research: sources/linux/drivers/gpu/drm/pl111/Makefile

## Purpose

This Makefile describes how the PL111 DRM driver object is composed. It collects core PL111 objects, conditionally includes platform/debug support, and connects the final object to `CONFIG_DRM_PL111`.

## Important APIs/Data Structures

The build target is `pl111_drm.o`. Its always-built components are:

- `pl111_display.o`
- `pl111_versatile.o`
- `pl111_drv.o`

Conditional components:

- `pl111_nomadik.o` when `CONFIG_ARCH_NOMADIK` is enabled.
- `pl111_debugfs.o` when `CONFIG_DEBUG_FS` is enabled.

The final linkage rule is `obj-$(CONFIG_DRM_PL111) += pl111_drm.o`.

## Control Flow

There is no runtime control flow. Kbuild expands the `pl111_drm-y` and `pl111_drm-$(CONFIG_*)` variables to produce a composite object when `DRM_PL111` is enabled.

## Dependencies

This file depends on the Kconfig symbol `CONFIG_DRM_PL111` and optional `CONFIG_ARCH_NOMADIK`/`CONFIG_DEBUG_FS`. It assumes the listed source files exist in the same directory.

## Integration Points

The Makefile ties Kconfig selection to the concrete PL111 source set. It also makes debugfs support purely conditional, matching the optional `pl111_debugfs_init()` implementation.

## Risks

Adding declarations or calls in core files to Nomadik/debugfs code without matching `#ifdef` or stubs would break configurations where the conditional object is not built. Missing a new source file from `pl111_drm-y` would cause unresolved symbols at link time.

## Test/Build Signals

Build signals include `CONFIG_DRM_PL111=y`, `CONFIG_DRM_PL111=m`, `CONFIG_DEBUG_FS=y/n`, and `CONFIG_ARCH_NOMADIK=y/n` matrix builds. Link success confirms conditional object coverage.
