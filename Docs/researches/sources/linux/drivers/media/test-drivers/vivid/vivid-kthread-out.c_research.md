# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-kthread-out.c

## Purpose
`vivid-kthread-out.c` implements the shared video/VBI/metadata output timing thread. It consumes queued output buffers at the configured output frame period, completes V4L2 requests, processes VBI/metadata payloads, assigns sequence/timestamps, and controls stream lifetime.

## Important APIs/Data Structures
Public APIs are `vivid_start_generating_vid_out()` and `vivid_stop_generating_vid_out()`. Internal APIs are `vivid_thread_vid_out()`, `vivid_thread_vid_out_tick()`, and `vivid_grab_controls()`. Key state lives in `struct vivid_dev`: output active lists, stream flags, sequence starts/counts, `timeperframe_vid_out`, field mode, error injection flags, control handlers, and `kthread_vid_out`.

## Control Flow
Starting either video, VBI, or metadata output creates or reuses one kthread and marks the selected stream active. The thread computes due buffer counts from jiffies, handles resync and field alternation, then calls the tick function under the device mutex. Each tick may drop buffers for error simulation, dequeues eligible active buffers, processes sliced VBI or metadata output, completes controls, returns buffers via vb2, and clears `dqbuf_error`. Stop drains only the selected stream list; the kthread exits only after all output streams stop.

## Dependencies
The file uses kernel kthreads/freezer/jiffies/div64/random, vb2 vmalloc, V4L2 event/ioctl/fh APIs, vivid video/VBI/radio/SDR/OSD/control headers, and `vivid_meta_out_process()`.

## Integration Points
Used by video output, VBI output, and metadata output queue callbacks. Capture loopback code reads `vid_out_active`, so this file intentionally leaves one video output buffer active when possible to support loopback.

## Risks
The “leave one pending” video-output behavior is important for loopback and easy to break. Shared `dqbuf_error` spans buffer types in one tick. Field-alternate sequencing halves video frame numbers but not all stream counters. Control grabbing must match output geometry controls and be released only after all output streams stop.

## Test/Build Signals
Build signals include missing output stream fields, vb2 APIs, or metadata/VBI helpers. Runtime signals include stable output streaming, loopback capture retaining a source buffer, sliced VBI processing, metadata-driven control changes, sequence wrap behavior, and clean stop with all active buffers returned as errors.
