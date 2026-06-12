# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-queue.h

## Purpose
This header defines the queue and buffer contracts used by the IPU6 ISYS video capture path. It lets the video layer embed a vb2 queue, track buffers in incoming and active driver lists, and pass groups of buffers to firmware as one frame-buffer set.

## Important APIs/Data Structures
`struct ipu6_isys_queue` embeds `struct vb2_queue`, list linkage into a stream, a spinlock, `active` and `incoming` lists, and the firmware output pin index. `struct ipu6_isys_buffer` is the per-buffer driver list node plus `str2mmio_flag` for firmware-reported hardware errors. `struct ipu6_isys_video_buffer` wraps `vb2_v4l2_buffer`, an ISYS buffer node, and the mapped DMA address. `struct ipu6_isys_buffer_list` represents one bundle with one buffer per participating output queue.

## Control Flow
The video node embeds `struct ipu6_isys_queue`; vb2 callbacks convert from `vb2_queue` back to this type with `vb2_queue_to_isys_queue()`. Queued buffers move from vb2 into `incoming`, then into a temporary `ipu6_isys_buffer_list`, then into `active` while firmware owns them, and finally back to vb2 when firmware reports completion.

## Dependencies
The header depends on Linux list and spinlock types, vb2 V4L2 buffer definitions, IPU6 firmware ABI declarations, and `ipu6-isys-video.h` for stream/video relationships.

## Integration Points
It exposes `ipu6_isys_queue_init()`, `ipu6_isys_buffer_list_queue()`, `ipu6_isys_buf_to_fw_frame_buf()`, and `ipu6_isys_queue_buf_ready()` to the video and ISYS ISR layers.

## Risks
The container macros require the embedding layout to stay stable. The header includes `ipu6-isys-video.h` while that header also includes this one, so forward declarations and include guards are important for avoiding recursive type-resolution issues.

## Test/Build Signals
Successful compilation confirms that the queue/video container macros resolve and that vb2 buffer sizes match `struct ipu6_isys_video_buffer`. Runtime validation comes from active/incoming list integrity during stream start, capture, and stream stop.
