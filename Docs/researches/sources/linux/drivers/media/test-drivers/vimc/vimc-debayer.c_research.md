# Research: sources/linux/drivers/media/test-drivers/vimc/vimc-debayer.c

## Purpose
`vimc-debayer.c` implements VIMC debayer processing subdevices. It accepts Bayer media bus formats on a sink pad, exposes RGB source formats on a source pad, and converts incoming Bayer frames to RGB frames using a configurable mean window.

## Important APIs and Data Structures
`vimc_debayer_device` embeds `vimc_ent_device`, `v4l2_subdev`, controls, two pads, an output frame buffer, RGB write callback, and virtual hardware state. Pixel-order mapping is defined by `vimc_debayer_pix_map`. Major callbacks are pad ops for code/frame-size/format handling, `vimc_debayer_s_stream()`, `vimc_debayer_process_frame()`, `vimc_debayer_s_ctrl()`, `vimc_debayer_add()`, and `vimc_debayer_release()`.

## Control Flow
Entity add creates controls, registers a two-pad subdev, and installs the process callback. Format setup clamps Bayer sink formats and propagates dimensions/colorimetry to the RGB source pad. Stream-on snapshots active formats and mean-window configuration, determines bytes per pixel and source format, and allocates the output frame. Per-frame processing visits each pixel, averages neighboring Bayer samples by color, and writes RGB or BGR bytes into the source frame.

## Dependencies
The file depends on V4L2 subdev, event, control, media-bus, vmalloc, moduleparam headers, and VIMC helpers from `vimc-common.h`.

## Integration Points
`vimc-core.c` creates Debayer A and Debayer B nodes. The streamer calls `process_frame()` between sensor and scaler/capture. The mean-window VIMC private control is exposed through the subdev control handler.

## Risks
Debayer processing is O(width x height x window area), so large frames and a large mean window are expensive. The code assumes incoming frame memory matches the active sink format captured at stream-on. Only RGB/BGR 24-bit output writing is implemented despite the source code list containing multiple bus codes. Active format changes are rejected while `src_frame` is allocated.

## Test and Build Signals
Tests should enumerate Bayer sink codes and RGB source codes, set formats, stream at minimum and maximum dimensions, adjust mean window control, validate link compatibility to scaler/capture, and compare output color order for known Bayer test patterns.
