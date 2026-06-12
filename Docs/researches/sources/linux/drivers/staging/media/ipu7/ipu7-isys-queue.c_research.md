# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-queue.c

## Purpose
This file implements the videobuf2 queue backend for IPU7 ISYS capture nodes. It maps user buffers for DMA, maintains incoming and active buffer lists per queue, coordinates multi-output stream buffer sets, sends capture commands to firmware, starts and stops streaming, and completes buffers when firmware reports pin data ready.

## Important APIs/Data Structures
- `ipu7_isys_queue_ops` binds vb2 callbacks for setup, buffer init/prepare/cleanup, queueing, and stream start/stop.
- `ipu7_isys_buffer_list` groups one buffer from each queue sharing a firmware stream.
- `ipu7_isys_buffer_list_queue()` moves grouped buffers to incoming/active lists or returns them to vb2.
- `ipu7_isys_buffer_to_fw_frame_buff()` fills `struct ipu7_insys_buffset` output pin addresses and frame ids.
- `ipu7_isys_queue_buf_ready()` handles firmware `PIN_DATA_READY` responses and completes the matching vb2 buffer.
- `ipu7_isys_queue_init()` configures the `vb2_queue` for DMA-SG capture.

## Control Flow
Buffer initialization maps the SG table through `ipu7_dma_map_sgtable()` and stores the DMA address in the video buffer. `buf_queue()` always appends the buffer to the incoming list, then, if the media pipeline and all related queues are streaming, attempts to pull one buffer from every queue into a buffer list. If the firmware stream is not yet running, it calls `ipu7_isys_stream_start()`; otherwise it converts the list to a firmware frame buffer set, moves buffers to active, and sends a capture command. `start_streaming()` sets up the media path and stream object, validates link format, opens firmware, initializes hardware, and starts the firmware stream once all queues in the VC group are streaming. `stop_streaming()` flushes/tears down firmware, releases the stream, returns remaining buffers with error, and closes firmware.

## Dependencies
This file depends on vb2 DMA-SG, V4L2/media entity APIs, IPU7 DMA helpers, firmware ISYS command helpers, the ISYS video/stream model, and firmware ABI structures from `ipu7_fw_isys_abi.h`.

## Integration Points
Video nodes call into this file through their `vb2_queue`. The queue code invokes `ipu7_isys_setup_video()`, `ipu7_isys_video_prepare_stream()`, `ipu7_isys_fw_open()`, `ipu7_isys_setup_hw()`, and `ipu7_isys_video_set_streaming()` from the video and platform layers. Firmware responses from `isys_isr_one()` are routed to `ipu7_isys_queue_buf_ready()` via `stream->output_pins[pin_id].pin_ready`.

## Risks
The driver must keep incoming/active list transitions synchronized with firmware command submission; a firmware response can arrive immediately after a command, so buffers are moved active before submission. Multi-queue streams can stall if any queue lacks a buffer. Error paths must carefully return grouped buffers to the correct state to avoid leaks or double completion. Address matching in `ipu7_isys_queue_buf_ready()` assumes firmware reports the same DMA address stored during buffer init.

## Test/Build Signals
Build checks vb2 callback signatures and firmware ABI field use. Runtime signals include successful `REQBUFS/QBUF/STREAMON`, no "active queue empty" or "Failed to find a matching video buffer" errors, monotonically assigned frame sequences/timestamps, clean `STREAMOFF`, and no DMA mapping leaks on buffer cleanup.
