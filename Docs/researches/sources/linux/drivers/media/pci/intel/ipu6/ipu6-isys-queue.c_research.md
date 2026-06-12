# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-queue.c

## Purpose
This file implements the IPU6 ISYS videobuf2 queue operations and the bridge between queued V4L2 capture buffers and firmware frame-buffer commands. It owns buffer DMA mapping, queue setup and preparation, start/stop streaming entry points, conversion of queued buffers into firmware ABI payloads, and completion of buffers when firmware reports `PIN_DATA_READY`.

## Important APIs/Data Structures
Key entry points are `ipu6_isys_queue_init()`, `ipu6_isys_buffer_list_queue()`, `ipu6_isys_buf_to_fw_frame_buf()`, and `ipu6_isys_queue_buf_ready()`. The file works with `struct ipu6_isys_queue`, `struct ipu6_isys_buffer`, `struct ipu6_isys_video_buffer`, and `struct ipu6_isys_buffer_list` from the matching header. It registers `ipu6_isys_queue_ops` with vb2 callbacks for setup, buffer init/prepare/cleanup, queueing, and stream start/stop.

## Control Flow
Buffers are mapped in `ipu6_isys_buf_init()`, sized in `ipu6_isys_queue_setup()`, prepared in `ipu6_isys_buf_prepare()`, and inserted into the queue's `incoming` list by `buf_queue()`. When all queues in a stream have at least one incoming buffer, `buffer_list_get()` builds one multi-output buffer set, `ipu6_isys_buf_to_fw_frame_buf()` fills firmware output pins, and the list is moved to `active` before `ipu6_fw_isys_complex_cmd()` is sent. `start_streaming()` validates the media pipeline, opens firmware, prepares the stream, and starts firmware once all queues are streaming. `stop_streaming()` flushes firmware state, removes the queue from the stream, and returns pending buffers.

## Dependencies
The implementation depends on vb2 DMA scatter-gather memory operations, V4L2/media graph helpers, IPU6 DMA helpers, IPU6 firmware ISYS commands, stream state from `ipu6-isys-video.*`, and core device state from `ipu6-isys.*`.

## Integration Points
It is called by video-node initialization through `ipu6_isys_queue_init()`, by firmware response handling through `ipu6_isys_queue_buf_ready()`, and by stream setup through `ipu6_isys_video_set_streaming()`, `ipu6_isys_fw_open()`, and `ipu6_isys_setup_video()`.

## Risks
Buffer list transitions rely on correct locking between per-queue spinlocks and the stream mutex. Firmware can return completions before software finishes bookkeeping, so active-list insertion must precede command submission. Error paths must return buffers with the correct vb2 state and mark `isys->need_reset` if active buffers remain after stream teardown.

## Test/Build Signals
Build coverage requires `videobuf2-v4l2`, `videobuf2-dma-sg`, media controller, and IPU6 firmware definitions. Runtime signals include successful `REQBUFS/QBUF/STREAMON`, no link-format validation failures, firmware stream open/start completions, and buffer completion events with monotonic timestamps and expected sequence numbers.
