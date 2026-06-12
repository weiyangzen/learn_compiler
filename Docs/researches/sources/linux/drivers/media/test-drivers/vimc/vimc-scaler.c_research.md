# Research: sources/linux/drivers/media/test-drivers/vimc/vimc-scaler.c

## Purpose
`vimc-scaler.c` implements a VIMC two-pad video scaler subdevice. It accepts non-Bayer formats, supports sink cropping, propagates or sets source dimensions, and generates a scaled output frame using nearest-neighbor-style coordinate mapping.

## Important APIs and Data Structures
`vimc_scaler_device` embeds `vimc_ent_device`, `v4l2_subdev`, two pads, a source frame buffer, and virtual hardware state containing sink/source formats, sink crop, and bytes per pixel. Pad callbacks include format enumeration, frame-size enumeration, get/set format, and get/set crop selection. Stream and frame processing are handled by `vimc_scaler_s_stream()` and `vimc_scaler_process_frame()`.

## Control Flow
Entity add registers a two-pad scaler subdev. Active state initialization sets both pads to 640x480 RGB888 and a full-frame sink crop. Sink format changes validate non-Bayer codes, clamp dimensions, reset crop, and propagate to source format. Crop selection is clamped inside sink bounds. Stream-on snapshots active formats/crop, computes source frame size, and allocates `src_frame`; frame processing maps each source pixel to a cropped sink coordinate and copies one pixel.

## Dependencies
The file depends on V4L2 media-bus, subdev, rectangle helpers, vmalloc, and shared VIMC format/colorimetry helpers from `vimc-common.h`.

## Integration Points
`vimc-core.c` places the scaler downstream of debayers or RGB/YUV input and upstream of RGB/YUV capture. The streamer calls its `process_frame` callback during capture streaming.

## Risks
The scaler rejects Bayer formats, so upstream debayer or RGB/YUV source format negotiation must be valid. It assumes `vimc_pix_map_by_code(format->code)` succeeds at stream-on after pad validation. Output buffer allocation is based on source dimensions and bytes per pixel; format changes are blocked while streaming.

## Test and Build Signals
Tests should enumerate non-Bayer codes, verify Bayer rejection, exercise crop set/get and bounds, stream scale-up and scale-down cases, confirm link validation to capture, and run streamoff cleanup under repeated start/stop cycles.
