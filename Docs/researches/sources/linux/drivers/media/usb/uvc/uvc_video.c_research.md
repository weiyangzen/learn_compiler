# Research: sources/linux/drivers/media/usb/uvc/uvc_video.c

## Purpose

This file implements UVC video transport. It performs USB class control transactions for probe/commit negotiation, applies device-specific probe fixups, decodes and encodes UVC payloads, reconstructs timestamps, maintains stream statistics, manages video URBs and DMA buffers, and handles streaming suspend/resume.

## Important APIs/Data Structures

- `uvc_query_ctrl()` is the generic UVC class control query helper with error-code translation from `UVC_VC_REQUEST_ERROR_CODE_CONTROL`.
- `uvc_probe_video()`, `uvc_video_init()`, `uvc_video_start_streaming()`, `uvc_video_stop_streaming()`, `uvc_video_suspend()`, and `uvc_video_resume()` are the main exported video entry points.
- `struct uvc_streaming_control` carries UVC probe/commit fields such as format index, frame index, frame interval, frame size, payload size, and clock frequency.
- `struct uvc_streaming` owns current format/frame state, transfer type, bulk decode state, metadata queue, URB array, sequence/FID tracking, stats, and clock samples.
- `struct uvc_urb` wraps each USB URB with noncoherent transfer memory, DMA metadata, async copy descriptors, and a work item.
- Decode handlers are selected per stream: `uvc_video_decode_isoc()`, `uvc_video_decode_bulk()`, `uvc_video_decode_isight()`, or `uvc_video_encode_bulk()`.

## Control Flow

- UVC control transport starts in `__uvc_query_ctrl()` and `uvc_query_ctrl()`. Short non-`GET_INFO` responses are zero-filled as a device quirk, stalls trigger a request-error query, and UVC error codes are mapped to Linux errno values.
- Probe/commit negotiation serializes or parses controls based on UVC version size, calls `uvc_fixup_video_ctrl()` to repair known bad firmware values, probes compression/bandwidth constraints, and commits selected parameters before transfer start.
- `uvc_video_init()` forces alternate setting zero, obtains default/current probe controls, chooses a valid default format/frame, selects the decode or encode callback, and initializes async copy work.
- Stream start initializes the clock, commits the current control, selects an isochronous alternate setting or bulk endpoint, allocates noncoherent URB buffers, submits all `UVC_URBS`, and optionally restores controls for known devices.
- URB completion validates status, finds current video and metadata buffers, resets async operation count, calls the stream decode/encode callback, then either resubmits immediately or queues memcpy work before resubmission.
- Capture decode begins with `uvc_video_decode_start()`, which validates payload headers, tracks FID changes, updates sequence/statistics/clock state, marks packet errors, and detects frame boundaries. Payload bytes are copied into buffers by async copy descriptors, and EOF or FID toggles advance buffers.
- Bulk capture persists header, payload size, and skip state across URBs. Isochronous capture processes each packet descriptor independently. Bulk output writes UVC headers and video data into outgoing URBs.
- Stop poisons URBs, flushes async work, frees URBs, optionally frees transfer buffers, and resets the interface or clears bulk halt on stream stop.

## Dependencies

- USB core transfer APIs: control messages, URBs, isochronous and bulk pipes, alternate settings, frame numbers, endpoint descriptors, reset, halt clear, and noncoherent DMA allocation.
- V4L2/videobuf2 buffer state from `struct uvc_buffer`, `struct vb2_v4l2_buffer`, and queue helpers declared in `uvcvideo.h`.
- JPEG marker definitions for MJPEG no-EOF detection.
- UVC descriptor and stream constants from `<linux/usb/video.h>` and UVC internal quirks from `uvcvideo.h`.
- Kernel timing, spinlock, workqueue, DMA, and unaligned-access helpers.

## Integration Points

- The V4L2 API layer calls `uvc_probe_video()` during `TRY_FMT`, `S_FMT`, and frame-interval changes, and streaming queue callbacks call the start/stop entry points.
- Metadata capture integrates with the UVC metadata node by filling `struct uvc_meta_buf` blocks that include system time, USB SOF, and selected payload-header bytes.
- Queue helpers provide current and next buffers; this file sets sequence numbers, timestamps, bytes used, error flags, and ready states before returning buffers to vb2.
- Device quirks from the UVC ID table affect probe fields, bandwidth estimation, FID handling, MJPEG EOF recovery, autosuspend wake behavior, and control restoration.
- Debugfs/statistics consumers use `uvc_video_stats_dump()` data populated by the decode path.

## Risks

- The URB completion path can run in atomic context and must not block. Expensive copies are deferred, but buffer references and URB resubmission ordering must remain balanced.
- FID/EOF handling is device-sensitive. Changes can break cameras that omit EOF, fail to toggle FID, emit empty EOF payloads, or split bulk payloads across URBs.
- Probe/commit fixups encode many firmware compatibility assumptions. Tightening validation without preserving quirks can regress existing devices.
- Suspend keeps vb2 queues intact while transfers are stopped. The `frozen` flag prevents completion-driven queue cancellation and must stay synchronized with URB poisoning.
- Noncoherent DMA allocation retries with shrinking packet counts. Transfer-size calculations must continue matching endpoint packet sizes and UVC payload limits.

## Test/Build Signals

- Build signal: this file depends on UVC internal queue/control declarations, USB DMA APIs, and V4L2 common helpers such as `v4l2_simplify_fraction()`.
- Runtime signal: successful `VIDIOC_STREAMON` should commit controls, submit all URBs, and produce increasing sequence numbers and timestamps; `VIDIOC_STREAMOFF` should poison URBs and free buffers without queue hangs.
- Debug signal: `UVC_DBG_VIDEO`, `UVC_DBG_FRAME`, `UVC_DBG_CLOCK`, and `UVC_DBG_STATS` expose negotiation, packet decode, timing, and stream-statistics behavior.
- Error signal: malformed payload headers increment invalid statistics; URB errors cancel queues except during frozen suspend; failed submit paths log the URB index or transfer status.
