# Research: sources/linux/drivers/media/test-drivers/vimc/vimc-sensor.c

## Purpose
`vimc-sensor.c` implements VIMC virtual camera sensor subdevices. It generates frames with the V4L2 test pattern generator, exposes format and image controls, supports optional on-screen text overlays, and provides timing information used by the streamer thread.

## Important APIs and Data Structures
The shared `vimc_sensor_device` structure contains subdev, TPG, controls, one source pad, frame buffer, pixel-rate/hblank/vblank controls, and virtual hardware state. Important callbacks include pad ops for code/size/format, `vimc_sensor_s_stream()`, `vimc_sensor_process_frame()`, `vimc_sensor_s_ctrl()`, `vimc_sensor_add()`, and `vimc_sensor_release()`.

## Control Flow
Entity add initializes controls, allocates TPG resources, registers a one-pad camera sensor subdev, and installs frame processing. Format set validates bus code and dimensions, updates active size, recalculates default vblank, and updates frame timing. Stream-on configures TPG from active format, computes frame size, updates jiffy interval from pixel rate and blanking, allocates the frame buffer, and records start time. Per-frame processing fills the TPG image and optionally overlays color order, control values, sensor size, or elapsed counters.

## Dependencies
The file depends on V4L2 media-bus, controls, events, subdevs, vmalloc, and `media/tpg/v4l2-tpg.h`, plus VIMC common helpers and constants.

## Integration Points
`vimc-core.c` creates two camera sensors and an RGB/YUV input using this same entity type. `vimc-streamer.c` detects sensor entities and reads `hw.fps_jiffies` to schedule frame generation. Debayer, raw capture, and scaler/capture paths consume sensor frames.

## Risks
The RGB/YUV input is currently implemented as a sensor, so it generates test patterns rather than accepting external data. Frame timing depends on control state and is stored in shared `hw` fields read by the streamer without a dedicated lock. On-screen text depends on font setup in core via `tpg_set_font()`.

## Test and Build Signals
Tests should enumerate bus codes and frame sizes, set formats, verify VBLANK recalculation, change TPG and OSD controls, stream raw and processed pipelines, and observe frame interval changes through vblank updates.
