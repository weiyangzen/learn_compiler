# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vid-out.c

## Purpose
Implements V4L2 video output support for the vivid test driver. It handles output vb2 queues, output format negotiation, compose/crop/selection state, framebuffer overlay ioctls, output/audio-output routing, standards, DV timings, and output stream parameters.

## Important APIs/Data Structures
Important exported symbols include `vivid_vid_out_qops`, `vivid_update_format_out`, `vivid_g_fmt_vid_out`, `vivid_try_fmt_vid_out`, `vivid_s_fmt_vid_out`, single-planar wrapper ioctls, `vivid_vid_out_g_selection`, `vivid_vid_out_s_selection`, `vivid_vid_out_g_pixelaspect`, overlay format handlers, `vivid_vid_out_overlay`, framebuffer get/set handlers, output/audio-output ioctls, `vivid_vid_out_s_std`, `vivid_vid_out_s_dv_timings`, and `vivid_vid_out_g_parm`. It uses `struct vivid_dev`, `struct vivid_fmt`, `struct vivid_buffer`, `struct vb2_queue`, `struct v4l2_pix_format_mplane`, `struct v4l2_framebuffer`, and `struct v4l2_output`.

## Control Flow
vb2 setup validates plane counts and sizes against the currently selected output format. Buffer validation rejects illegal field values, prepare sets payload sizes and data offsets, and queued buffers are appended to the output active list under `dev->slock`. Streaming initializes sequence state, starts output generation, and returns active buffers to queued state on failure. Try/set format clamps dimensions, field, colorspace, plane sizes, and selection state, then commits only when the output queue is not busy. Selection and overlay operations update sink/source rectangles used for output and possible loopback into capture.

## Dependencies
Depends on V4L2, videobuf2, v4l2-rect helpers, DV timings, and local vivid headers `vivid-core.h`, `vivid-vid-common.h`, `vivid-kthread-out.h`, and `vivid-vid-out.h`.

## Integration Points
The vivid core installs these ioctl handlers for output nodes and `vivid_vid_out_qops` for output vb2 queues. Output state is consumed by capture loopback checks in common code and by the output kthread that consumes queued buffers. HDMI and S-video output state interacts with connected input instances and source-change event delivery.

## Risks
Output queue and format state must stay synchronized or queued userspace buffers can be interpreted with the wrong plane layout. Loopback compatibility depends on output rectangles, field mode, standards, and formats matching capture state exactly. Framebuffer and overlay ioctls accept userspace-provided geometry and capability flags, so bounds adjustment is critical.

## Test/Build Signals
Build signals are successful vivid output object compilation and matching prototypes in `vivid-vid-out.h`. Runtime signals include `v4l2-compliance` output/overlay tests passing, successful streaming with single- and multi-planar output formats, clean stop-streaming buffer return, and capture loopback working only under matching output configuration.
