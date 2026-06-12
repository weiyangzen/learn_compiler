# Research: sources/linux/drivers/gpu/drm/sti/sti_drv.c

## Purpose
`sti_drv.c` is the DRM master driver for the STMicroelectronics display subsystem. It registers all STi platform subdrivers, allocates the DRM device, initializes mode configuration, binds component children, registers DRM userspace interfaces, and exposes debugfs FPS controls.

## Important APIs/Data Structures
Important objects are `sti_driver`, `sti_mode_config_funcs`, `sti_ops`, `sti_platform_driver`, and the `drivers[]` platform-driver list. Key functions are `sti_init()`, `sti_cleanup()`, `sti_bind()`, `sti_unbind()`, `sti_platform_probe()`, `sti_drm_init()`, and `sti_drm_exit()`. Debugfs helpers use `sti_drm_fps_get()`, `sti_drm_fps_set()`, and `sti_drm_fps_dbg_show()`.

## Control Flow
Module init exits early for firmware-only DRM mode, then registers TVOUT, HQVDP, HDMI, HDA, DVO, VTG, compositor, and master platform drivers. Platform probe sets a 32-bit coherent DMA mask, populates child devices, and starts DRM component probing. Master bind allocates a DRM device, initializes private state and mode config, binds all components, registers the DRM device, resets mode config, and starts DRM client setup. Unbind unregisters the DRM device and tears down mode config, polling, atomic state, and components.

## Dependencies
The file depends on Linux component/OF/platform/DMA APIs, DRM atomic/GEM DMA/fbdev/client/debugfs helpers, and local `sti_drv.h` and `sti_plane.h`.

## Integration Points
All component subdrivers are registered from this file. `sti_private` stores `drm_dev` and compositor state used by the rest of the driver. Debugfs FPS files inspect every registered STi plane.

## Risks
Component binding order and error cleanup are critical because child drivers allocate encoders, planes, bridges, and connectors. The shutdown path calls `drm_atomic_helper_shutdown()` through platform drvdata, so drvdata must remain the DRM device after bind.

## Test/Build Signals
Build signals include successful linkage of all listed platform drivers. Runtime signals are `/dev/dri` registration, child component bind success, mode config reset, client/fbdev setup, and debugfs `fps_get`/`fps_show` files.
