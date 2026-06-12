# Research: sources/linux/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-byteproc.c

## Purpose
This file implements the DCMIPP byte-processing subdevice. It passes media-bus formats through, exposes crop and compose selections, configures hardware decimation and crop registers, and forwards stream enable/disable to the upstream input subdevice.

## Important APIs and Data Structures
- `dcmipp_byteproc_pix_map_list[]` maps supported media-bus codes to bytes per pixel.
- `struct dcmipp_byteproc_device` embeds `dcmipp_ent_device`, a V4L2 subdevice, device pointer, and MMIO base.
- Default pad formats are 640x480 RGB565 with DCMIPP default colorimetry.
- Selection helpers model hardware ordering: compose on sink pad represents decimation before crop, and crop on source pad represents crop after decimation.
- `dcmipp_byteproc_configure_scale_crop()` programs decimation bits in `DCMIPP_P0PPCR` and crop start/size registers `DCMIPP_P0SCSTR`/`DCMIPP_P0SCSZR`.

## Control Flow
Entity init allocates the byteproc object and registers a two-pad scaler subdevice. Initial state sets both pads to the default format and initializes compose/crop rectangles. Sink `set_fmt` validates code, clamps even dimensions, resets crop/compose to full frame, and mirrors the format to the source pad. Source `set_fmt` reports the sink code but uses the current crop size. `get_selection` and `set_selection` enforce that compose is only on the sink pad and crop is only on the source pad.

On stream enable, the subdevice finds its upstream remote subdevice, configures decimation and crop from active state, then enables the upstream stream. JPEG bypasses decimation/crop programming. Stream disable simply disables the upstream stream.

## Dependencies
The file depends on V4L2 subdevice state, media graph helpers, V4L2 rectangle helpers, vmalloc header inclusion, common DCMIPP register wrappers, and colorimetry clamping from `dcmipp-common.h`.

## Integration Points
`dcmipp-core.c` instantiates this entity as `dcmipp_dump_postproc` between input and byte capture. The capture node's link validation relies on this subdevice's source format matching the video-node format. Stream enable/disable forms one link in the chain from byte capture back to input/source.

## Risks
Decimation supports only discrete ratios: horizontal 1/2 or 1/4 depending on bytes per pixel and vertical 1/2; requested compose sizes are snapped to those limits. Crop start/size X coordinates are programmed in 32-bit words using bytes-per-pixel math, so odd dimensions or unsupported bpp could misprogram hardware if validation changes. Bayer/JPEG formats disable compose scaling, which may surprise userspace expecting arbitrary scaling. Reconfiguration is blocked while streaming.

## Test and Build Signals
Build signals are successful linkage into `stm32-dcmipp.o`. Runtime checks include media-bus code/frame-size enumeration, selection ioctls returning expected sink-compose/source-crop behavior, decimation register changes for supported ratios, crop register programming for valid rectangles, streaming through to the upstream input subdev, and link validation with bytecap after selection changes.
