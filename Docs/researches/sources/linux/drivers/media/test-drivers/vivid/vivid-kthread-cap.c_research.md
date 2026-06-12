# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-kthread-cap.c

## Purpose
`vivid-kthread-cap.c` implements the shared video/VBI/metadata capture generator thread. It fills video buffers from the test pattern generator or from looped output buffers, generates VBI and metadata buffers, assigns sequence/timestamp values, and manages capture stream start/stop.

## Important APIs/Data Structures
Public APIs are `vivid_start_generating_vid_cap()` and `vivid_stop_generating_vid_cap()`. Major internal helpers include `vivid_fillbuff()`, `vivid_thread_vid_cap()`, `vivid_thread_vid_cap_tick()`, `vivid_copy_buffer()`, `vivid_precalc_copy_rects()`, `plane_vaddr()`, `scale_line()`, and `blend_line()`. Important structures are `struct vivid_dev`, `struct vivid_buffer`, `struct tpg_data`, `struct v4l2_rect`, vb2 buffers, active buffer lists, and sequence/timing fields.

## Control Flow
Start creates one kthread shared by video, VBI, and metadata capture streams, initializing per-stream sequence starts. The thread computes elapsed jiffies against `timeperframe_vid_cap`, handles sequence resync/wrap, locks the device, dequeues active buffers, fills them, completes request controls, timestamps them, and returns them through vb2. Stop marks the specific stream inactive, drains its active list with error state, and stops the thread when no capture-related stream remains.

## Dependencies
The file depends on vb2, V4L2 events/ioctl/fh/rect helpers, kthreads/freezer, random/jiffies/div64, TPG APIs, video capture/output format helpers, radio/VBI/OSD/control headers, and metadata capture filling.

## Integration Points
Called from video capture, VBI capture, and metadata capture queue `start_streaming`/`stop_streaming` callbacks. It reads output-device active queues for loopback and OSD overlay composition, and calls `vivid_raw_vbi_cap_process()`, `vivid_sliced_vbi_cap_process()`, and `vivid_meta_cap_fillbuff()`.

## Risks
Cross-instance loopback uses `mutex_trylock()` to avoid deadlocks, which can fall back to generated pattern frames. Scaling/overlay code depends on rectangle math, plane offsets, chromakey/alpha flags, and packed-pixel alignment. Timestamp assignment occurs around `vb2_buffer_done()`, so ordering assumptions should be checked against vb2 users. Shared `dqbuf_error` affects all dequeued buffer types in a tick.

## Test/Build Signals
Build signals include missing TPG/vb2/V4L2 helper symbols and struct field drift. Runtime signals are successful video/VBI/meta capture streaming, sequence continuity across field modes, loopback output-to-capture behavior, OSD blending, dropped-buffer/error-injection behavior, and timestamp source/wrap tests.
