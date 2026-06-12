# Research: sources/linux/drivers/gpu/drm/sysfb/simpledrm.c

## Purpose
This file implements the generic DRM/KMS driver for simple-framebuffer platform devices supplied by firmware or bootloaders.

## Important APIs/Data Structures
`struct simpledrm_device` embeds `struct drm_sysfb_device` and conditionally tracks clocks, regulators, and power-domain attachments in addition to KMS objects. Helpers parse platform data or device-tree properties for width, height, stride, format, memory region, and panel physical size.

## Control Flow
Device creation allocates the DRM device, keeps firmware-provided clocks/regulators/power domains active, reads simplefb configuration from platform data or OF, defaults zero stride to minimum pitch, maps either reserved system memory or IORESOURCE_MEM framebuffer memory, initializes fixed-mode KMS objects through shared sysfb callbacks, and resets mode config. Probe registers the DRM device and starts client setup; remove unplugs it.

## Dependencies
It depends on aperture helpers, OF address/reserved-memory parsing, optional common clock, regulator, and generic PM domain APIs, simplefb platform data, DRM GEM shmem/fbdev helpers, and the shared sysfb helper stack.

## Integration Points
The platform driver binds to `"simple-framebuffer"` and an OF compatible of the same name. It is the broad fallback DRM driver for firmware scanout buffers and uses common sysfb plane/CRTC/connector behavior.

## Risks
Clock, regulator, and PM-domain errors are often logged and tolerated to preserve display availability, which can hide firmware/device-tree mismatches. Reserved-memory has priority over `reg`, and the driver warns when both exist. Incorrect format strings or stride values fail probe. The driver assumes boot firmware has already programmed display hardware.

## Test/Build Signals
Build validation should cover OF and platform-data configurations with optional clock/regulator/PM-domain code enabled and disabled. Runtime tests should verify reserved-memory and IO memory mapping paths, simplefb format parsing, client setup, fixed modes, and resource cleanup on unload.
