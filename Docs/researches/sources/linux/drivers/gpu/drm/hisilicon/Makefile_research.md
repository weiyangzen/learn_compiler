# Research: sources/linux/drivers/gpu/drm/hisilicon/Makefile

## Purpose

This Makefile routes enabled Hisilicon DRM driver Kconfig symbols to their subdirectories. It is the build aggregation point for Hibmc and Kirin DRM drivers.

## Important APIs/Data Structures

- `obj-$(CONFIG_DRM_HISI_HIBMC) += hibmc/` builds the Hibmc DRM driver directory when selected.
- `obj-$(CONFIG_DRM_HISI_KIRIN) += kirin/` builds the Kirin DRM driver directory when selected.

## Control Flow

There is no runtime control flow. During kbuild evaluation, each enabled config symbol appends a subdirectory to the build. Disabled symbols omit the corresponding directory.

## Dependencies

This file depends on child Kconfig symbols being defined by `drivers/gpu/drm/hisilicon/Kconfig`. It assumes the `hibmc/` and `kirin/` directories each contain their own Makefile.

## Integration Points

- `CONFIG_DRM_HISI_HIBMC` leads to `sources/linux/drivers/gpu/drm/hisilicon/hibmc/Makefile`, which builds `hibmc-drm.o`.
- `CONFIG_DRM_HISI_KIRIN` leads to the Kirin driver build.
- The file is consumed by the parent DRM build system when descending into Hisilicon drivers.

## Risks

- A mismatch between Kconfig symbol names and Makefile variables would silently skip building a selected driver.
- Adding a new Hisilicon DRM driver requires updating both Kconfig source aggregation and this Makefile.

## Test/Build Signals

- Build signal: enabling `CONFIG_DRM_HISI_HIBMC` descends into `hibmc/`; enabling `CONFIG_DRM_HISI_KIRIN` descends into `kirin/`.
- Failure signal: selected symbols without built objects indicate a Makefile/Kconfig wiring problem.
