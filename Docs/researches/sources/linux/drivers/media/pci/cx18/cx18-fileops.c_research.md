# Research: sources/linux/drivers/media/pci/cx18/cx18-fileops.c

## Purpose
This file implements V4L2 file-level operations and stream ownership for cx18 capture devices. It handles open, read, poll, close, stream claiming/releasing, capture start/stop, user-buffer copying, radio switching, muting, and vb2 timeout handling.

## Important APIs/Data Structures
Public functions include `cx18_v4l2_open()`, `cx18_v4l2_read()`, `cx18_v4l2_enc_poll()`, `cx18_v4l2_close()`, `cx18_start_capture()`, `cx18_stop_capture()`, `cx18_claim_stream()`, `cx18_release_stream()`, `cx18_mute()`, `cx18_unmute()`, and `cx18_vb_timeout()`. The implementation works with `struct cx18_open_id`, `struct cx18_stream`, `struct cx18_mdl`, `struct cx18_buffer`, and VBI insertion state.

## Control Flow
Open serializes on `serialize_lock`, performs first-open firmware initialization, creates a V4L2 file handle, and handles radio mode if needed. Read starts capture if necessary, then waits/dequeues full MDLs, byteswaps/processes MPG/VBI data, optionally splices driver-generated sliced VBI packets into MPEG PS output, copies to user space, and returns MDLs to firmware. Poll can lazily start capture and reports readable data, events, or EOF. Close stops capture, releases vb2 ownership, unwinds radio mode, deletes the file handle, and releases claims.

## Dependencies
It depends on queues, VBI processing, audio routing, mailbox APIs, SCB/stream helpers, controls, ioctl helpers, cards, and V4L2 events/vb2.

## Integration Points
Video devices registered by stream setup use these callbacks. Mailbox DMA completion fills `q_full` queues read here. Controls and ioctl state determine formats, stream type, VBI insertion, and radio behavior.

## Risks
Stream claim/release has special associated-stream handling for MPG/VBI/IDX, so leaks or premature release can break VBI insertion or index reads. Blocking read waits must handle signals and EOS correctly. MPEG PS splice-point scanning is format-specific and explicitly not suitable for TS.

## Test/Build Signals
Build validates file operation signatures and queue APIs. Runtime signals include successful open triggering firmware init once, reads returning data, nonblocking reads returning `-EAGAIN`, poll waking on DMA completion, clean close after capture, and no busy conflicts between simultaneous stream users.
