# Research: sources/linux/drivers/media/mc/Makefile

## Purpose
This Makefile composes the media-controller core object from its implementation files and selects it when media support is enabled.

## Important APIs/Data Structures
- `mc-objs` includes `mc-device.o`, `mc-devnode.o`, `mc-entity.o`, and `mc-request.o`.
- `mc-dev-allocator.o` is added when `CONFIG_USB` is nonempty.
- `obj-$(CONFIG_MEDIA_SUPPORT) += mc.o` links the aggregate object into the media subsystem.

## Control Flow
There is no runtime control flow. The file defines build-time object aggregation for the media controller.

## Dependencies
- Controlled primarily by `CONFIG_MEDIA_SUPPORT`.
- USB-specific shared media-device allocation is compiled only for USB-capable builds.

## Integration Points
- The aggregate `mc.o` provides core exported symbols for media devices, devnodes, graph entities, pipelines, links, and requests.
- USB media drivers get the shared allocator API only when USB support is present.

## Risks
- Missing an object from `mc-objs` would break exported symbol availability across the media subsystem.
- Conditional allocator inclusion means USB allocation APIs need separate build coverage from non-USB media-controller builds.

## Test/Build Signals
- Build with `CONFIG_MEDIA_SUPPORT=y/m` to ensure `mc.o` links.
- Build with and without `CONFIG_USB` to verify the allocator object is included or omitted correctly.
