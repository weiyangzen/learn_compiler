# Research: sources/linux/drivers/gpu/drm/hyperv/Makefile

## Purpose
- Defines the kbuild composition for the Hyper-V synthetic video DRM driver.
- Combines driver lifecycle, KMS modeset, and VMBus protocol implementation into the `hyperv_drm` object.

## Important APIs/Data Structures
- `hyperv_drm-y` lists `hyperv_drm_drv.o`, `hyperv_drm_modeset.o`, and `hyperv_drm_proto.o`.
- `obj-$(CONFIG_DRM_HYPERV)` maps the Kconfig symbol to the composite driver object.

## Control Flow
- At build time, enabling `CONFIG_DRM_HYPERV` compiles and links the three Hyper-V DRM translation units.
- No runtime flow exists in this file.

## Dependencies
- Driven by the `DRM_HYPERV` Kconfig symbol.
- Assumes the lifecycle, modeset, and protocol files are always built together because they share `hyperv_drm.h` APIs.

## Integration Points
- Connects the VMBus/PCI probe code, DRM KMS setup, and synthetic video protocol layer in one module.

## Risks
- Omitting any object would cause missing-symbol link failures or a driver without modeset/protocol functionality.
- Build-only changes are easy to overlook because the runtime driver code lives elsewhere.

## Test/Build Signals
- Successful kbuild and module link of `hyperv_drm.o` are the direct signals.
- Link failures around `hyperv_mode_config_init()` or protocol helpers point to this object list.
