# Research: sources/linux/drivers/gpu/drm/armada/Kconfig

## Purpose
Defines the `DRM_ARMADA` kernel configuration option for Marvell Armada SoC DRM support.

## Important APIs/Data Structures
- `config DRM_ARMADA` is a tristate option.
- Dependencies: `DRM`, `HAVE_CLK`, `ARM`, and `MMU`.
- Selects `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, and conditionally `FB_IOMEM_HELPERS` for fbdev emulation.

## Control Flow
There is no runtime flow. Kconfig evaluation controls whether the Armada DRM module can be built and which helper subsystems are selected with it.

## Dependencies
- Depends on ARM/MMU platforms with clock support and DRM core.
- Connects to the local `Makefile` through `obj-$(CONFIG_DRM_ARMADA)`.

## Integration Points
- Enables the Armada LCD controller driver for Armada 510 devices.
- The help text documents that the driver provides KMS and buffer management, not acceleration.

## Risks
- Missing helper selections can cause build failures when fbdev or KMS helper APIs are referenced.
- The ARM-only dependency excludes non-ARM build testing for this driver.

## Test/Build Signals
- Build signal is `CONFIG_DRM_ARMADA=m` or `y` compiling `armada.o`.
- Configuration tools should show the driver only when DRM, ARM, MMU, and clock support are available.
