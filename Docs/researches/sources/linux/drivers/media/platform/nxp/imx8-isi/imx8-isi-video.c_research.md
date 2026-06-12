# Research: sources/linux/drivers/media/platform/nxp/imx8-isi/imx8-isi-video.c

## Purpose

This file implements the i.MX8 ISI capture video node. It exposes a V4L2 multi-planar capture device attached to an ISI pipe, manages supported pixel formats, owns vb2 buffer queues, programs output buffers into ISI ping-pong registers, and completes frames from pipe IRQ callbacks.

## Important APIs/Data Structures

- `mxc_isi_formats[]` maps media bus codes to V4L2 fourcc values, ISI input/output register encodings, memory/color plane counts, bit depths, subsampling, and encoding classes.
- `mxc_isi_format_by_fourcc()`, `mxc_isi_format_enum()`, and `mxc_isi_format_try()` are reusable format helpers shared with M2M.
- `struct mxc_isi_video` state is used for active pixel format, vb2 queue, controls, pending/active/discard lists, locks, and frame counter.
- `struct mxc_isi_buffer` carries the vb2 buffer, DMA plane addresses, list node, discard flag, and hardware buffer ID.
- Exported helpers `mxc_isi_video_queue_setup()`, `mxc_isi_video_buffer_init()`, and `mxc_isi_video_buffer_prepare()` are used by this file and the M2M driver.

## Control Flow

- `mxc_isi_video_register()` initializes default capture format, video device fields, vb2 DMA-contig queue, media pad, controls, registers the video node, and links the pipe source pad to the capture entity.
- Format ioctls enumerate all capture formats or formats compatible with a requested bus code, clamp frame dimensions and plane sizes, and reject format changes while the queue is busy.
- `mxc_isi_vb2_prepare_streaming()` acquires the pipe, starts or joins the media pipeline, validates the capture format against the pipe source format, and allocates discard buffers.
- `mxc_isi_vb2_start_streaming()` programs channel output format and controls, places discard buffers on the discard list, queues the first two hardware buffers, resets sequence state, and enables the pipe.
- `mxc_isi_video_frame_write_done()` handles frame interrupts. It identifies which hardware buffer completed, queues the next pending or discard buffer into the same buffer slot, detects frame-end races, completes non-discard vb2 buffers, and preserves ordering when interrupts are missed.
- Stop/unprepare paths disable the pipe, release channel ownership, return active and pending buffers, free discard buffers, stop the pipeline, and release pipe resources.
- Suspend moves active buffers back to pending/discard lists; resume reinitializes the channel, requeues the first buffers, and re-enables the pipe.

## Dependencies

- Uses V4L2, media controller, V4L2 controls/events, vb2 DMA-contig, runtime PM, DMA allocation, spinlocks, and mutexes.
- Includes `imx8-isi-core.h` for video/pipe/channel structures and `imx8-isi-regs.h` for format and status constants.
- Depends on the pipe subdev's active source format matching the capture video format before streaming.

## Integration Points

- The capture video node is the sink entity for an ISI pipe and is wired through an immutable media pad link.
- The pipe IRQ callback is the core handoff between hardware frame completion and vb2 buffer completion.
- M2M code reuses this file's format and buffer sizing helpers to keep memory layout behavior consistent.
- Runtime PM is held while the video file is open, while media pipeline ownership is held only during streaming.

## Risks

- Ping-pong buffer management is race-sensitive because shadow registers are not observable; missed interrupts or address-load races require conservative frame-count handling.
- Discard buffers are required when userspace cannot keep two output buffers queued; allocation or list corruption can stall capture.
- The source contains an empty initializer entry inside `mxc_isi_formats[]` and duplicated `.buf_init` in `mxc_isi_vb2_qops`; these are visible build/review hazards.
- Format validation must remain aligned with pipe source pad format or the hardware may write frames with unexpected layout.

## Test/Build Signals

- Build should catch duplicate initializer warnings or syntax issues in the format table and vb2 ops table.
- V4L2 tests should exercise `QUERYCAP`, format enumeration by `mbus_code`, frame-size enumeration, buffer allocation, streaming, and event subscription.
- Runtime signals include monotonic timestamps, increasing sequence numbers, no out-of-order completions under interrupt stress, and correct behavior when only one userspace buffer is queued.
- Suspend/resume while streaming should preserve queued buffer order and restart the media pipeline cleanly.
