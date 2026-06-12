# Research: sources/linux/drivers/media/platform/ti/davinci/vpif_display.h

## Purpose
This header defines the display-side object model for the DaVinci VPIF V4L2 output driver.

## Important APIs/Data Structures
It defines `VPIF_DISPLAY_VERSION`, field validation and alignment macros, maximum device counts, object indices, and `enum vpif_channel_id` for channel 2 and channel 3 video output. `struct video_obj` stores selected field mode, latest-only flag, standard, and DV timings. `struct vpif_disp_buffer` wraps a `vb2_v4l2_buffer`. `struct common_obj` stores current/next buffers, current format, vb2 queue, DMA queue, IRQ lock, mutex, Y/C offsets, address callback, and dimensions. `struct channel_obj` combines the video device, field state, output index, selected subdevice, VPIF parameters, common objects, and video settings. `struct vpif_device` owns the V4L2 device, display channels, subdevice array, and display platform config.

## Control Flow
The header has no runtime control flow. The `set_addr` function pointer is assigned by `vpif_display.c` based on channel and Y/C mux mode, then used in stream start and interrupt buffer rotation. State fields in `common_obj` and `channel_obj` drive the display IRQ state machine.

## Dependencies
It includes videobuf2 DMA-contig, V4L2 device definitions, and shared `vpif.h`. Display platform config types are available through the shared VPIF type include chain.

## Integration Points
This file connects `vpif_display.c` to the common VPIF register API and to platform output configuration. The object shapes mirror the capture header but use display channel IDs, output selection, and display-specific fields.

## Risks
`VPIF_NUMOBJECTS` is fixed at one despite placeholder indices for VBI/HBI. The display implementation assumes these structures are initialized consistently before userspace ioctls and stream operations. Buffer ownership spans vb2, interrupt handler, and stop cleanup paths.

## Test/Build Signals
Successful compilation of `vpif_display.c` confirms the structural contract. Runtime signals include valid channel object allocation, initialized queues/locks, correct output index/subdevice assignment, and stable buffer state transitions during output streaming.
