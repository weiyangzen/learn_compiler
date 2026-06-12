# Research: sources/linux/drivers/staging/media/atomisp/pci/atomisp_fops.c

## Purpose
This file implements AtomISP V4L2 file operations and videobuf2 queue operations. It handles device open/release, runtime PM transitions, vb2 buffer allocation/mapping/cleanup, queuing frames into CSS, and queuing associated metadata/3A/DIS buffers.

## Important APIs/Data Structures
Exported objects are `atomisp_vb2_ops` and `atomisp_fops`. The main exported function is `atomisp_qbuffers_to_css`.

Important internal functions include `atomisp_queue_setup`, `atomisp_buf_init`, `atomisp_buf_queue`, `atomisp_buf_cleanup`, `atomisp_open`, and `atomisp_release`. Queue helpers handle one metadata buffer, one 3A buffer, one DIS buffer, or multiple video buffers to CSS.

Key structures are `struct atomisp_video_pipe`, `struct atomisp_sub_device`, CSS `struct ia_css_frame`, vb2 buffers/queues, and AtomISP-owned active, waiting, in-CSS, and statistics queues.

## Control Flow
On open, the file handle is initialized, the ISP mutex is taken, attached camera presence and single-open policy are checked, runtime PM powers the device, and AtomISP/CSS subdevice state is reset. On release, `vb2_fop_release` stops queue activity, the user count is decremented, CSS statistic/internal buffers are freed, sensor power is turned off, CSS streams/pipes are destroyed, and runtime PM powers the device down.

Queue setup obtains CSS frame info. If userspace requested buffers before setting a format, it forces a default YUV420 format through `atomisp_set_fmt`, then retries frame-info retrieval. It allocates CSS statistics buffers and exposes a single vb2 plane sized from `pipe->pix.sizeimage`.

Buffer init initializes an `ia_css_frame` from CSS frame info and maps the vmalloc-backed vb2 buffer into HMM with `hmm_create_from_vmalloc_buf`. Buffer cleanup clears per-frame parameter slots and frees the HMM handle.

When userspace queues a buffer, the driver validates the pipe, flushes CPU cache globally unless vb2 cache-sync skipping is set, places the frame on either the active queue or the waiting-for-parameter queue, and if streaming is active either handles pending per-frame parameters or queues frames to CSS.

`atomisp_qbuffers_to_css` selects the CSS pipe based on copy mode, VFPP mode, and run mode, then `atomisp_q_video_buffers_to_css` moves frames from active queue to CSS up to `ATOMISP_CSS_Q_DEPTH`, applies per-frame parameters before enqueue, and opportunistically queues 3A, metadata, and DIS buffers.

## Dependencies
This file depends on vb2 vmalloc memory ops, V4L2 file helpers, runtime PM, HMM buffer mapping, CSS frame APIs, AtomISP command helpers for parameter application and buffer completion, and the CSS compatibility layer for queueing statistic and frame buffers.

## Integration Points
`atomisp_ioctl.c` provides `atomisp_start_streaming`, `atomisp_stop_streaming`, `atomisp_pipe_check`, and statistic allocation used by `atomisp_vb2_ops`. The video node setup in `atomisp_subdev.c` attaches these vb2 ops to `asd->video_out`. CSS event completion later moves buffers out of `buffers_in_css`.

## Risks
The file uses global `wbinvd()` as a broad cache workaround, which is expensive and architecture-sensitive. Queue ownership is split across spinlocks and the ISP mutex; any new path moving frames between lists must preserve lock ordering. Per-frame parameter association is index-based and must be cleared on cleanup. Single-open semantics may surprise userspace but protect shared CSS state. HMM mapping failures and mismatched CSS frame sizes produce hard queue failures.

## Test/Build Signals
Build requires vb2-vmalloc, HMM, CSS frame, and AtomISP command symbols. Runtime signals include successful open/close PM transitions, `VIDIOC_REQBUFS` without prior `S_FMT`, mmap/DMABUF queueing, stream-time buffer replenishment, metadata/3A/DIS queueing when enabled, and no leaked buffers after stream-off/release.
