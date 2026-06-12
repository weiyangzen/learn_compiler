# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vid-cap.c

## Purpose
Implements V4L2 video capture support for the vivid test driver. It handles capture queue operations, capture format negotiation, crop/compose/selection state, input/audio/tuner ioctls, fake signal quality, standards, DV timings, EDID, frame-size enumeration, and stream parameters.

## Important APIs/Data Structures
Important entry points include `vivid_vid_cap_qops`, `vivid_update_quality`, `vivid_update_format_cap`, `vivid_get_video_aspect`, `vivid_g_fmt_vid_cap`, `vivid_try_fmt_vid_cap`, `vivid_s_fmt_vid_cap`, `vivid_vid_cap_g_selection`, `vivid_vid_cap_s_selection`, `vidioc_enum_input`, `vidioc_s_input`, `vivid_video_g_tuner`, `vivid_video_s_frequency`, `vidioc_querystd`, `vivid_vid_cap_s_std`, `vivid_vid_cap_s_dv_timings`, `vidioc_s_edid`, `vidioc_enum_framesizes`, and `vivid_vid_cap_s_parm`. The file uses `struct vivid_dev`, `struct vivid_fmt`, `struct v4l2_pix_format_mplane`, `struct v4l2_selection`, `struct v4l2_dv_timings`, `struct v4l2_edid`, and videobuf2 `struct vb2_queue`/`struct vb2_buffer`.

## Control Flow
Queue setup and buffer prepare derive plane sizes from the test-pattern generator, selected format, data offsets, field mode, and capture rectangle. Streaming starts by resetting sequence state, preparing blanking flags, and calling `vivid_start_generating_vid_cap`; failures return queued buffers to `VB2_BUF_STATE_QUEUED`. Format update reacts to webcam, SDTV, S-video, and HDMI inputs by choosing source dimensions, frame interval, field mode, colorspace controls, crop/compose bounds, and pixel/video aspect. Try/set format clamps requested dimensions, bytes-per-line, field, colorspace, and plane sizes before committing state when the queue is idle.

## Dependencies
Depends on Linux V4L2, videobuf2, v4l2-rect helpers, DV timing helpers, events, `prandom`, and vmalloc support. Local dependencies are `vivid-core.h`, `vivid-vid-common.h`, `vivid-kthread-cap.h`, and `vivid-vid-cap.h`.

## Integration Points
The file is wired into vivid video-device ioctl tables through the functions declared in `vivid-vid-cap.h` and into vb2 through `vivid_vid_cap_qops`. It coordinates with the capture kthread that generates frames, the common format table from `vivid-vid-common.c`, CEC/EDID state for HDMI inputs, VBI devices for source-change notifications, and output-loopback state through `vivid_input_is_connected_to`.

## Risks
Selection and format changes must reject busy queues or userspace could see buffers with inconsistent layout. Interlaced and alternate-field handling has special cases for file I/O and half-height compose rectangles. EDID and source-change logic crosses capture/output instances and can return stale data if connection indexes are inconsistent. Error-injection flags deliberately force vb2 failures, so tests must distinguish expected injected errors from regressions.

## Test/Build Signals
Build signals are successful compilation of the vivid test driver with this source and no prototype mismatches with `vivid-vid-cap.h`. Runtime signals include `v4l2-compliance` passing capture format, selection, standard, timing, EDID, tuner, and streaming tests; successful capture streaming for webcam/TV/S-video/HDMI modes; and clean vb2 start/stop behavior without leaked active buffers.
