# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/Makefile

## Purpose
This Makefile builds the Komeda DRM driver as a composite object and sets include paths for shared display headers and local Komeda headers.

## Important APIs/data structures
`ccflags-y` adds `../include` and the local directory. `komeda-y` lists generic Komeda objects, including driver, device, format, color, pipeline, framebuffer, KMS, CRTC, plane, writeback connector, private objects, and event handling. It then adds D71-specific device and component objects. `obj-$(CONFIG_DRM_KOMEDA) += komeda.o` emits the final driver object.

## Control flow
The kernel build system collects all `komeda-y` objects into `komeda.o` when `CONFIG_DRM_KOMEDA` is enabled.

## Dependencies
Dependencies are mostly expressed by the source includes and Kconfig helper selections. The object list assumes `komeda_wb_connector.o` exists alongside the listed files.

## Integration points
This is the build integration point between generic Komeda KMS code and D71 chip-specific implementation.

## Risks
Object ordering is not generally semantic, but missing objects cause unresolved symbols, especially writeback, private object, and D71 callback symbols.

## Test/build signals
`make M=drivers/gpu/drm/arm/display/komeda` or a full DRM build with `CONFIG_DRM_KOMEDA=m/y` should compile all listed objects and link `komeda.o`.
