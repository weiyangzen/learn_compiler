# Research: sources/linux/drivers/media/platform/renesas/rzv2h-ivc/Kconfig

## Purpose

This Kconfig file declares the Renesas RZ/V2H(P) Input Video Control block driver option.

## Important APIs/Data Structures

- `CONFIG_VIDEO_RZV2H_IVC` is a `tristate` option that builds the `rzv2h-ivc` module or built-in driver.
- Dependencies require V4L platform drivers, `VIDEO_DEV`, Renesas architecture or compile-test coverage, OF, and PM.
- Selected symbols provide `VIDEOBUF2_DMA_CONTIG`, `MEDIA_CONTROLLER`, and `VIDEO_V4L2_SUBDEV_API`.

## Control Flow

There is no runtime control flow. During kernel configuration, this entry controls whether the adjacent Makefile contributes the composite IVC object to the build.

## Dependencies

The option encodes that the IVC driver is an OF-described platform media driver requiring power-management support and DMA-contiguous vb2 buffers. The `COMPILE_TEST` branch allows build coverage outside Renesas platforms.

## Integration Points

This symbol is consumed by `rzv2h-ivc/Makefile` to build `rzv2h-ivc.o` from device, subdevice, and video source files. It also communicates the expected module name in help text.

## Risks

If dependencies drift from the actual C code, builds can fail when required PM, media, subdev, or vb2 APIs are unavailable. If dependencies are too strict, compile-test and cross-platform validation are reduced.

## Test/Build Signals

Signals are Kconfig visibility, `CONFIG_VIDEO_RZV2H_IVC=m/y`, successful compile-test builds, and module output named `rzv2h-ivc`.
