# Research: sources/linux/drivers/media/platform/renesas/rzg2l-cru/Kconfig

## Purpose

This Kconfig file declares the build-time configuration entries for the RZ/G2L camera pipeline pieces: the MIPI CSI-2 receiver and the Camera Receiving Unit.

## Important APIs/Data Structures

- `CONFIG_VIDEO_RZG2L_CSI2` controls the `rzg2l-csi2` module.
- `CONFIG_VIDEO_RZG2L_CRU` controls the `rzg2l-cru` module.
- Both entries are `tristate`, allowing built-in, module, or disabled builds.
- Selected symbols include `MEDIA_CONTROLLER`, `V4L2_FWNODE`, and `VIDEO_V4L2_SUBDEV_API`; the CRU also selects `VIDEOBUF2_DMA_CONTIG`, while CSI-2 selects `RESET_CONTROLLER`.

## Control Flow

There is no runtime control flow. During kernel configuration, these entries become visible when Renesas architecture or compile-test builds are enabled, platform V4L2 drivers are enabled, and the required OF/video dependencies are present. The selected symbols then shape what the Makefile can compile and which media APIs are available to the C files.

## Dependencies

Both options depend on `ARCH_RENESAS || COMPILE_TEST`, `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, and `OF`. The dependency list encodes that these drivers are platform/OF media drivers and can be compile-tested outside Renesas builds.

## Integration Points

The entries feed `rzg2l-cru/Makefile`, where `CONFIG_VIDEO_RZG2L_CSI2` builds `rzg2l-csi2.o` and `CONFIG_VIDEO_RZG2L_CRU` builds the linked `rzg2l-cru.o` object. They also determine module names shown in help text.

## Risks

Missing selected dependencies would surface as compile failures in the C files, especially media-controller graph, V4L2 fwnode, subdev state, or vb2 DMA-contig APIs. Overly broad dependencies could expose unsupported hardware options on unrelated platforms; overly narrow dependencies would reduce compile-test coverage.

## Test/Build Signals

Useful signals are `make menuconfig` visibility, `CONFIG_VIDEO_RZG2L_CSI2=m/y`, `CONFIG_VIDEO_RZG2L_CRU=m/y`, successful module builds named `rzg2l-csi2` and `rzg2l-cru`, and compile-test builds on non-Renesas architectures.
