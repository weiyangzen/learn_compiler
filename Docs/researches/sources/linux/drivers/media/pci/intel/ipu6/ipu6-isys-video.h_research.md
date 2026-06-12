# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-video.h

## Purpose
This header defines the ISYS video-node, stream, pixel-format, and watermark contracts shared between queue handling, core ISYS probing/ISR code, and CSI-2 subdevice integration.

## Important APIs/Data Structures
`struct ipu6_isys_pixelformat` maps userspace pixel formats to media-bus and firmware formats. `struct ipu6_isys_stream` represents one firmware stream and tracks completions, sequence/timestamp state, queues, output-pin mapping, source, VC, and errors. `struct ipu6_isys_video` embeds the queue, media pad, `video_device`, video/meta formats, current stream, CSI-2 pointer, source stream, VC/data type, and watermark.

## Control Flow
Video devices call `ipu6_isys_video_init()` during ISYS registration and are later linked to CSI-2 source pads. Queue callbacks use the stream helpers to prepare/open/start firmware and to map queue output pins. ISR code uses stream query helpers by firmware handle or source/VC and releases references through `ipu6_isys_put_stream()`.

## Dependencies
The header depends on Linux atomics, completions, mutex/list primitives, V4L2 device/media definitions, and `ipu6-isys-queue.h` for queue and buffer-list types.

## Integration Points
It is the shared type boundary between `ipu6-isys-video.c`, `ipu6-isys-queue.c`, and `ipu6-isys.c`. CSI-2 integration uses `IPU6_ISYS_OUTPUT_PINS`, stream VC state, and source stream data to associate media routes with firmware pins.

## Risks
`IPU6_ISYS_OUTPUT_PINS` caps firmware output mapping; new hardware outputs require coordinated ABI changes. Stream reference counting is external to the structure, so callers must pair query/get with `ipu6_isys_put_stream()`. Completion fields assume one command sequence per stream at a time.

## Test/Build Signals
Compile-time signals include successful resolution of queue/video circular type use. Runtime signals include stable stream handles, balanced stream references, correct output-pin queue lookup, and sequence/timestamp updates on SOF and buffer-ready events.
