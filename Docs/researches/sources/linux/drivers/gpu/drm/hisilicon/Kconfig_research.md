# Research: sources/linux/drivers/gpu/drm/hisilicon/Kconfig

## Purpose

This Kconfig file is the top-level Hisilicon DRM configuration include. It does not define a symbol itself; it sources the Hibmc and Kirin DRM driver Kconfig files and documents that the list should remain alphabetically sorted.

## Important APIs/Data Structures

- `source "drivers/gpu/drm/hisilicon/hibmc/Kconfig"` includes the Hibmc DRM option.
- `source "drivers/gpu/drm/hisilicon/kirin/Kconfig"` includes the Kirin DRM option.

## Control Flow

Kconfig processing enters this file from the broader DRM Kconfig tree and then recursively loads the listed child Kconfig files. The ordering determines menu presentation, not runtime driver behavior.

## Dependencies

The file depends on the referenced child Kconfig paths existing and defining their own symbols and dependencies. It inherits the context from the parent DRM Kconfig menu.

## Integration Points

- The Hibmc Kconfig controls `CONFIG_DRM_HISI_HIBMC`, which is used by the Hisilicon Makefile to build `hibmc/`.
- The Kirin Kconfig controls `CONFIG_DRM_HISI_KIRIN`, which similarly selects the `kirin/` subdirectory.
- This file is the aggregation point for Hisilicon DRM drivers in the kernel configuration UI.

## Risks

- Removing or misspelling a `source` path makes the corresponding driver unavailable in configuration.
- The sorted-list convention is manual; new entries can drift unless maintainers preserve it.
- Because this file has no dependencies of its own, child Kconfig files must fully express build requirements.

## Test/Build Signals

- Configuration signal: the DRM configuration menu shows Hibmc and Kirin driver options after this file is sourced.
- Build signal: selecting child symbols causes the top-level Hisilicon Makefile entries to compile the expected subdirectories.
