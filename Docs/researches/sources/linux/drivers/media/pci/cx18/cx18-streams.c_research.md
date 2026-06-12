# Research: sources/linux/drivers/media/pci/cx18/cx18-streams.c

## Purpose
Owns cx18 stream lifecycle: V4L2/DVB device preparation and registration, vb2 setup for YUV capture, firmware capture task creation, MDL submission, stream start/stop, and cleanup.

## Important APIs/Data Structures
Exports `cx18_streams_setup`, `cx18_streams_register`, `cx18_streams_cleanup`, `cx18_stream_rotate_idx_mdls`, `cx18_out_work_handler`, `cx18_start_v4l2_encode_stream`, `cx18_stop_v4l2_encode_stream`, `cx18_stop_all_captures`, `cx18_find_handle`, and `cx18_handle_to_stream`. Central data includes `cx18_stream_info`, `struct cx18_stream`, vb2 queues, `struct video_device`, and cx2341x handler state.

## Control Flow
Setup loops over stream types, initializes stream queues/work/timers, allocates buffers, and creates TS DVB state when hardware supports it. Registration publishes DVB and V4L2 devices. Starting an encode stream creates a firmware task, selects channel type, applies shared analog/VBI/cx2341x parameters, configures MDLs, queues MDLs to firmware, and issues capture start. Stopping sets STOPPING, sends capture stop/release/destroy commands, updates capture counters, disables interrupts when the last capture ends, and wakes waiters.

## Dependencies
Depends on cx18 queue, mailbox, I2C, ioctl, card, SCB, DVB, file operation, V4L2, vb2, and cx2341x control APIs.

## Integration Points
Invoked from probe/remove paths, file operations, DVB startup, capture ioctl paths, and firmware interrupt/workqueue handling. It coordinates with `cx18-queue.c` for MDLs and `cx18-vbi.c` for VBI setup/processing.

## Risks
Many settings are shared by firmware across analog capture types, so changing start order or omitting setup commands can affect other streams. Capture counters gate global interrupt and control busy state. YUV vb2 handling must clear queued buffers correctly on start failure or stop.

## Test/Build Signals
Build checks V4L2/vb2/DVB API compatibility. Runtime signals include device node registration logs, firmware command errors, capture start failures, buffer timeout behavior, and successful MPEG/YUV/VBI/PCM/TS streaming.
