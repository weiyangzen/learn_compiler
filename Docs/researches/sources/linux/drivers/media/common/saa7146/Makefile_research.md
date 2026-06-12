# Research: sources/linux/drivers/media/common/saa7146/Makefile

## Purpose
This Makefile defines how the common SAA7146 core and video/VBI helper modules are assembled from their source files.

## Important APIs/Data Structures
- `saa7146-objs := saa7146_i2c.o saa7146_core.o` builds the base module.
- `saa7146_vv-objs := saa7146_fops.o saa7146_video.o saa7146_hlp.o saa7146_vbi.o` builds the V4L2/video/VBI support module.
- `obj-$(CONFIG_VIDEO_SAA7146)` and `obj-$(CONFIG_VIDEO_SAA7146_VV)` connect objects to Kconfig symbols.

## Control Flow
There is no runtime flow. Kbuild uses the object lists to link either built-in objects or loadable modules depending on the resolved Kconfig state.

## Dependencies
- Depends on the Kconfig symbols defined in the same directory.
- Object grouping encodes link-time symbol availability between core and VV helper pieces.

## Integration Points
Board drivers link against exported symbols from `saa7146.o` and optionally `saa7146_vv.o`. The split allows non-video SAA7146 users to avoid V4L2/vb2 helper code.

## Risks
- Moving source files between object lists can change exported symbol placement and module dependencies.
- The video/VBI object requires core symbols, matching the Kconfig `select VIDEO_SAA7146` relationship.

## Test/Build Signals
- Build signal: `CONFIG_VIDEO_SAA7146=m` should produce a base module containing core and I2C support.
- Build signal: `CONFIG_VIDEO_SAA7146_VV=m` should produce a second module containing fops, video, helper, and VBI support.
