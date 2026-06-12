# Research: sources/linux/drivers/media/platform/ti/davinci/vpif_capture.h

## Purpose
This header defines the capture-side object model for the DaVinci VPIF V4L2 capture driver.

## Important APIs/Data Structures
It defines `VPIF_CAPTURE_VERSION`, field validation macro `VPIF_VALID_FIELD`, capture channel count constants, and `enum vpif_channel_id` for channel 0 and channel 1 video capture. `struct video_obj` stores selected buffer field, standard, and DV timings. `struct vpif_cap_buffer` wraps a `vb2_v4l2_buffer`. `struct common_obj` stores current/next buffers, current format, vb2 queue, DMA queue, interrupt lock, mutex, address callback, buffer offsets, and dimensions. `struct channel_obj` combines the V4L2 video device, field state, selected input/subdevice, VPIF parameters, common objects, and video settings. `struct vpif_device` owns the V4L2 device, channel objects, subdevice array, async notifier, and capture platform config.

## Control Flow
The header has no executable control flow, but `vpif_capture.c` uses these structures throughout stream start/stop, IRQ buffer rotation, input routing, and ioctl handling. The `set_addr` callback in `common_obj` is assigned at stream start based on channel and mux mode.

## Dependencies
It includes videobuf2 DMA-contig, V4L2 device definitions, and shared `vpif.h`. Platform configuration types come transitively through `vpif.h`.

## Integration Points
This is the structural interface between capture implementation code and the shared VPIF core. The async notifier field integrates external subdevices; `vpif_device.config` points at board or DT-derived capture configuration.

## Risks
The structure layout is tightly coupled to `vpif_capture.c`. The capture driver assumes `VPIF_NUMBER_OF_OBJECTS` is one, with TODO comments in the implementation for VBI/HBI support. Buffer and interrupt state are split between mutex-protected queue setup/ioctl paths and spinlock-protected IRQ paths.

## Test/Build Signals
Successful compilation of `vpif_capture.c` is the main build signal. Runtime signals include correct initialization of `common_obj` queues/locks, stable channel object lookup from video device private data, and valid async notifier state during probe/remove.
