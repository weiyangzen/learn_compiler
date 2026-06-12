# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_drv.c

## Purpose
This is the Exynos DRM master driver. It defines the DRM driver object, ioctl table, file open/close state, component master bind/unbind, platform driver registration order, virtual devices, and module init/exit.

## Important APIs/data structures
- `exynos_drm_driver` advertises modeset, GEM, atomic, and render features.
- `exynos_ioctls[]` exposes GEM, VIDI, G2D, and IPP ioctls.
- `struct exynos_drm_driver_info` records platform driver pointers and flags for component, virtual, and FIMC-filtered devices.
- `exynos_drm_bind()` allocates the DRM device and private state, initializes mode config, binds all components, initializes vblank, registers the DRM device, and starts DRM clients.
- `exynos_drm_platform_driver` is the virtual master platform driver named `exynos-drm`.

## Control flow
Module init first registers virtual platform devices, then registers all platform drivers in a deliberate order with CRTC providers before connector/bridge drivers. The master platform probe finds component devices for all registered component drivers and adds a component master. Master bind allocates `struct exynos_drm_private`, initializes DRM mode config, computes encoder clone masks, binds subcomponents, initializes vblank, resets modes, enables polling, registers the DRM device, and launches client setup. Unbind reverses this sequence, including atomic shutdown and DMA cleanup. File open allocates per-file private state and initializes G2D state; postclose releases G2D resources and the private allocation.

## Dependencies
This file depends on Linux component, platform device, runtime PM, DMA mask, and user access APIs. DRM dependencies include core driver, atomic helpers, ioctl, file, vblank, probe helpers, and client setup. Local dependencies include framebuffer, fbdev, GEM, G2D, IPP, plane, and VIDI headers plus external platform driver declarations in `exynos_drm_drv.h`.

## Integration points
Every Exynos subdriver in the listed set participates through the platform-driver array, the component framework, or the ioctl table. GEM and fbdev hooks are attached to the DRM driver. G2D and IPP ioctls are available even when compiled out through stub functions. DMA cleanup coordinates with subdriver calls to `exynos_drm_register_dma()`.

## Risks
Driver order matters: connector drivers before CRTC drivers would fail CRTC mask setup. `exynos_drm_match_add()` returns `-ENODEV` if no components are found, so missing compatible devices prevent master creation. Any component bind failure unwinds the whole DRM device. FIMC devices are conditionally filtered by alias mask, so device-tree aliases and module parameter values affect which hardware joins DRM instead of another subsystem.

## Test/build signals
Build signals are broad because the driver references many optional platform drivers behind `IS_ENABLED`. Runtime signals include module load without firmware-driver-only rejection, successful component master bind, DRM device registration as `exynos`, working open/close paths, and ioctl availability matching configured features.
