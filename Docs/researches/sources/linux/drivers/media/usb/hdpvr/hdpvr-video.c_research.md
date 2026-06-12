# Research: sources/linux/drivers/media/usb/hdpvr/hdpvr-video.c

## Purpose
Implements the HD PVR V4L2 video node, read/poll streaming path, USB bulk buffer management, encoder start/stop ioctls, input/audio selection, DV timing/standard ioctls, and V4L2 control registration.

## Important APIs/Data Structures
- `struct hdpvr_fh` extends `v4l2_fh` with `legacy_mode` for old format behavior.
- `hdpvr_dv_timings[]` lists supported component timings.
- Buffer helpers manage `struct hdpvr_buffer` entries on `free_buff_list` and `rec_buff_list`.
- `hdpvr_fops`, `hdpvr_ioctl_ops`, `hdpvr_ctrl_ops`, and `hdpvr_video_template` define the V4L2 surface.

## Control Flow
`hdpvr_register_videodev()` initializes controls, defaults, work item, and registers the video device. Reads and polls lazily start streaming from idle state. `hdpvr_start_streaming()` validates input signal, sends encoder start requests, marks status streaming, and schedules `hdpvr_transmit_buffers()`, which submits free URBs. Bulk callbacks mark buffers ready and wake readers. `hdpvr_read()` copies completed URB payloads to userspace, recycles buffers, and restarts streaming after timeouts. Stop requests shut the encoder down, wake/flush the worker, kill URBs, and drain device buffers.

## Dependencies
Uses USB bulk URBs/coherent buffers, V4L2 file/ioctl/control/event APIs, V4L2 DV timing helpers, waitqueues, workqueues, and helpers from `hdpvr-control.c`.

## Integration Points
Called by `hdpvr-core.c` for buffer allocation and video registration. V4L2 controls update `struct hdpvr_options` and call hardware-control helpers. Userspace interacts through read/poll and standard V4L2 ioctls.

## Risks
The source copy contains duplicated code fragments around `usb_bulk_msg()` and `iname[]`, which would be compile risks in this tree. Streaming state is shared among reads, poll, release, and encoder commands, so `io_mutex` ownership is critical. Error handling maps many start failures to `-EIO`, and `hdpvr_set_options()` failures may surface later.

## Test/Build Signals
Build should validate C syntax, control IDs, and V4L2 ioctl signatures. Runtime tests should cover open/read/poll, nonblocking reads, encoder start/stop ownership, input/audio changes while idle vs streaming, DV timing queries, signal loss/restart, and disconnect during active reads.
