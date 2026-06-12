# Research: sources/linux/drivers/video/fbdev/kyro/STG4000OverlayDevice.c

## Purpose

This file programs the STG4000 video overlay plane. It resets overlay registers, creates a YUV overlay surface layout, configures blend mode, computes scaled viewport parameters, and enables overlay display.

## Important APIs/Data Structures

- `ResetOverlayRegisters()` clears overlay address, size, format, scaling, decimation, and blend registers to default values.
- `CreateOverlaySurface()` configures linear or planar overlay memory addresses, stride, U/V plane offsets, and pixel-format bits.
- `SetOverlayBlendMode()` programs graphics, color-key, per-pixel-alpha, global-alpha, and combined modes.
- `SetOverlayViewPort()` computes clipping, decimation, horizontal/vertical scaling, line-store stride, window start/end, and writes the relevant DAC overlay registers.
- `EnableOverlayPlane()` enables overlay format and video stream bits.
- `adwDecim8[]` is the vertical decimation pattern table.

## Control Flow

Overlay creation validates width and height against hardware maxima, calculates 16-byte stride for linear format or Y-plane stride for planar format, writes overlay base address and format selection, and for planar overlays calculates aligned U and V offsets plus UV stride.

Viewport setting begins with source and destination bounds, derives vertical decimation and scaler values, writes `DACOverlayVtDec`, then calculates horizontal decimation and scaling with alignment constraints that differ for planar and linear formats. It updates `DACVerticalScal`, `DACOverlaySize`, `DACVidWinStart`, `DACVidWinEnd`, `DACPixelFormat`, and `DACHorizontalScal`.

## Dependencies

The file depends on kernel errno/types, `STG4000Reg.h` for `STG4000REG`, MMIO macros, bit-clearing macros, and `OVRL_BLEND_MODE`, plus `STG4000Interface.h` declarations.

## Integration Points

`fbdev.c` calls these helpers from Kyro overlay ioctls. It tracks overlay offset and stride globally, while this file tracks current overlay width, height, stride, and linear/planar mode in file-static variables used by viewport setup.

## Risks

Overlay state is file-static and therefore not multi-card safe. The planar UV size expression contains subtle precedence-sensitive arithmetic, so alignment and buffer sizing need review. Scaling and decimation math has many edge cases for zero or tiny dimensions and can return `-EINVAL`. Incorrect offsets may make overlay memory overlap framebuffer memory.

## Test/Build Signals

Build signals include successful linkage with Kyro ioctl code. Runtime signals include `KYRO_IOCTL_OVERLAY_CREATE` returning stride/UV stride values, `KYRO_IOCTL_OVERLAY_VIEWPORT_SET` displaying the overlay at the requested rectangle, and no artifacts when scaling down through vertical decimation paths.
