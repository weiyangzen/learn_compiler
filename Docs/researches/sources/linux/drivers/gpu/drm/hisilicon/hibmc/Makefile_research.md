# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/Makefile

## Purpose

This Makefile defines the composite Hibmc DRM driver object. It links the core driver, display engine, VDAC, I2C, DisplayPort AUX/link/hardware/serdes support, DP integration, and debugfs implementation into `hibmc-drm.o`.

## Important APIs/Data Structures

- `hibmc-drm-y` lists `hibmc_drm_drv.o`, `hibmc_drm_de.o`, `hibmc_drm_vdac.o`, `hibmc_drm_i2c.o`, `dp/dp_aux.o`, `dp/dp_link.o`, `dp/dp_hw.o`, `dp/dp_serdes.o`, `hibmc_drm_dp.o`, and `hibmc_drm_debugfs.o`.
- `obj-$(CONFIG_DRM_HISI_HIBMC) += hibmc-drm.o` connects the composite object to the Kconfig symbol.

## Control Flow

There is no runtime control flow. Kbuild compiles the listed objects and links them into one driver object when `CONFIG_DRM_HISI_HIBMC` is enabled.

## Dependencies

The Makefile depends on `CONFIG_DRM_HISI_HIBMC` and on each listed source file providing the expected Hibmc symbols. DP-related object inclusion assumes the Kconfig-selected DisplayPort helper dependencies are available.

## Integration Points

- `dp/dp_aux.o` provides AUX channel support declared in `dp_comm.h`.
- `dp/dp_link.o`, `dp/dp_hw.o`, and `dp/dp_serdes.o` provide DP training, register, and PHY support for `hibmc_drm_dp.o`.
- Core display, VDAC, I2C, and debugfs files are linked into the same module, so internal symbols can resolve across the composite object.

## Risks

- Omitting a DP object would break DisplayPort bring-up or produce unresolved symbols.
- Adding new Hibmc functionality requires maintaining this object list; otherwise the source will not be built.
- The composite module couples DP support into the base Hibmc driver build, so compile failures in any listed object disable the whole module.

## Test/Build Signals

- Build signal: enabling `CONFIG_DRM_HISI_HIBMC` compiles and links `hibmc-drm.o` from all listed objects.
- Link signal: unresolved `hibmc_dp_*` or core Hibmc symbols indicate the object list is incomplete or out of sync.
