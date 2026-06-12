# Research: sources/linux/drivers/media/platform/marvell/Makefile

## Purpose
This Makefile composes Marvell camera modules from platform glue objects and the shared Marvell camera core.

## Important APIs/Data Structures
- `obj-$(CONFIG_VIDEO_CAFE_CCIC) += cafe_ccic.o mcam-core.o`.
- `cafe_ccic-y := cafe-driver.o`.
- `obj-$(CONFIG_VIDEO_MMP_CAMERA) += mmp_camera.o mcam-core.o`.
- `mmp_camera-y := mmp-driver.o`.

## Control Flow
There is no runtime control flow. The file controls module/object composition at build time.

## Dependencies
- Driven by `CONFIG_VIDEO_CAFE_CCIC` and `CONFIG_VIDEO_MMP_CAMERA`.
- Both configurations include `mcam-core.o`, which exports the shared registration, IRQ, shutdown, suspend, and resume functions.

## Integration Points
- Connects `cafe-driver.c` and `mmp-driver.c` to their common `mcam-core.c` implementation.
- Produces separate platform-facing module names, `cafe_ccic` and `mmp_camera`, while sharing core capture code.

## Risks
- If both drivers are built as modules, shared `mcam-core.o` linkage must be handled correctly by Kbuild.
- The platform glue files depend on exported symbols from `mcam-core.c`; omissions here would fail at link time.

## Test/Build Signals
- Build each Kconfig symbol independently and together.
- Link output should include each platform object plus exactly the shared core needed by that configuration.
