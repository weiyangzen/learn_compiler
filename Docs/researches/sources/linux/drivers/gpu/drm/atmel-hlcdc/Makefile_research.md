# Research: sources/linux/drivers/gpu/drm/atmel-hlcdc/Makefile

## Purpose
The Makefile defines the object composition for the Atmel HLCDC DRM driver.

## Important APIs/Data Structures
`atmel-hlcdc-dc-y` aggregates `atmel_hlcdc_crtc.o`, `atmel_hlcdc_dc.o`, `atmel_hlcdc_output.o`, and `atmel_hlcdc_plane.o`. `obj-$(CONFIG_DRM_ATMEL_HLCDC)` links the aggregate object into the kernel or module.

## Control Flow
Kbuild includes these objects only when `DRM_ATMEL_HLCDC` is enabled. The aggregate name maps to the driver module/object built from the four source files.

## Dependencies
The Makefile depends on the Kconfig symbol from the same directory. Its object list mirrors internal symbol dependencies: DC probe calls plane, CRTC, and output creation functions.

## Integration Points
This file binds the driver source split into one loadable unit, ensuring the exported internal functions in `atmel_hlcdc_dc.h` resolve within the aggregate object.

## Risks
Omitting any object breaks internal references such as `atmel_hlcdc_create_planes()`, `atmel_hlcdc_crtc_create()`, or `atmel_hlcdc_create_outputs()`. Adding new source files later requires updating this aggregation.

## Test/Build Signals
The key signal is successful build of `atmel-hlcdc-dc.o` under `CONFIG_DRM_ATMEL_HLCDC`. Link errors would quickly reveal stale object membership.
