# Research: sources/linux/drivers/gpu/drm/hyperv/Kconfig

## Purpose
- Defines the configuration option for the Hyper-V synthetic video DRM/KMS driver.
- Captures the required DRM, PCI, VMBus, shmem GEM, and KMS helper dependencies.

## Important APIs/Data Structures
- `config DRM_HYPERV` is a tristate option that builds the module as `hyperv_drm` when selected as module.
- Dependencies are `DRM`, `PCI`, and `HYPERV_VMBUS`.
- Selects `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, and `DRM_GEM_SHMEM_HELPER`.

## Control Flow
- No runtime flow exists. The option controls whether the companion Makefile builds the Hyper-V DRM objects.

## Dependencies
- Depends on both PCI and VMBus because the driver uses PCI aperture/resource discovery and VMBus protocol messaging to the synthetic video service.
- The shmem GEM helper selection matches the modeset code's use of shadow/shmem framebuffers copied into VRAM.

## Integration Points
- Drives `obj-$(CONFIG_DRM_HYPERV)` in the Hyper-V DRM Makefile.
- Documents that users should disable the older Hyper-V framebuffer driver if they want DRM to be the default.

## Risks
- Missing helper selections would surface as build failures in `hyperv_drm_drv.c` or `hyperv_drm_modeset.c`.
- Configuration conflicts with `CONFIG_FB_HYPERV` are documented but not enforced here.

## Test/Build Signals
- Successful build under `CONFIG_DRM_HYPERV=y/m` is the primary signal.
- Booting a Hyper-V VM with this option validates that VMBus and PCI prerequisites are sufficient.
