# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_drv.c

## Purpose
`sun4i_drv.c` is the DRM master driver for Allwinner sun4i display engines. It allocates the DRM device, discovers component pipelines from device tree, binds all display components in a breadth-first order, initializes KMS/fbdev support, and handles system suspend/resume.

## Important APIs/Data Structures
`sun4i_drv_driver` defines the DRM driver with GEM DMA and fbdev DMA operations. `drm_sun4i_gem_dumb_create()` aligns pitches to even byte counts for YUV hardware constraints. `struct endpoint_list` wraps a kfifo of OF nodes for breadth-first graph traversal. Component master operations are `sun4i_drv_bind()` and `sun4i_drv_unbind()`.

## Control Flow
Probe sets a 32-bit DMA mask and max segment size, seeds the endpoint FIFO from `allwinner,pipelines`, traverses endpoints breadth-first, and adds component matches for supported nodes. If components are found, it registers a component master. Bind allocates `drm_device` and `struct sun4i_drv`, initializes frontend/engine/TCON lists, claims reserved memory, initializes mode config, binds all components, initializes vblank, removes conflicting firmware framebuffers, calls `sun4i_framebuffer_init()`, starts polling, registers DRM, and sets up clients. Unbind unregisters DRM, shuts down atomic state, unbinds components, releases reserved memory, and drops the DRM device.

## Dependencies
The file depends on DRM core, atomic helpers, GEM DMA/fbdev helpers, aperture helpers, component framework, OF graph, reserved memory, kfifo, DMA mapping, and local frontend/framebuffer/TCON/TCON TOP headers.

## Integration Points
Device-tree compatibles for many Allwinner display-engine generations bind here. The driver coordinates component drivers for frontend, backend/mixer, TCON, HDMI, DSI, TV, and TCON TOP by walking OF graph topology.

## Risks
The breadth-first traversal is topology-sensitive and includes special cases for TCON TOP loops, panel endpoints, disabled frontends, connectors, and unsupported DEU nodes. The driver intentionally limits DMA to 32-bit addresses even though newer hardware may support more. If any required component fails to bind, the entire DRM device is not registered.

## Test/Build Signals
Build with `CONFIG_DRM_SUN4I` should compile the DRM master. Runtime tests should verify component discovery from `allwinner,pipelines`, multi-pipeline encoder association, reserved-memory handling, simplefb removal, DRM registration, fbdev/client setup, and suspend/resume through `drm_mode_config_helper_suspend/resume`.
