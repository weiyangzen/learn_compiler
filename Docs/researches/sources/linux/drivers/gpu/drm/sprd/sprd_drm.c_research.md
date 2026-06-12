# Research: sources/linux/drivers/gpu/drm/sprd/sprd_drm.c

## Purpose
Implements the Unisoc DRM master platform driver and module lifecycle.

## Important APIs/data structures
Defines `sprd_drm_drv`, mode config helpers, component master ops, `sprd_drm_driver`, and the platform driver array containing master, DPU, and DSI drivers.

## Control flow
Module init registers all platform drivers unless firmware-only DRM drivers are requested. Master probe uses `drm_of_component_probe()`. Bind allocates the DRM device, initializes mode config, binds all components, initializes vblank, resets modeset state, starts KMS polling, and registers the DRM device. Unbind unregisters DRM, stops polling, and unbinds components.

## Dependencies
Depends on DRM core, GEM DMA helpers, atomic helpers, OF graph/component framework, platform bus, and vblank helpers.

## Integration points
Coordinates `sprd_dpu_driver` and `sprd_dsi_driver` declared in `sprd_drm.h`. Device tree compatible is `sprd,display-subsystem`.

## Risks
Component binding order and DT graph correctness are essential. Failure after partial bind must unbind cleanly. Shutdown handles missing DRM driver data defensively.

## Test/build signals
Builds into `sprd-drm.o`. Runtime signals are successful component bind, `drm_vblank_init()`, DRM registration, and clean shutdown via `drm_atomic_helper_shutdown()`.
