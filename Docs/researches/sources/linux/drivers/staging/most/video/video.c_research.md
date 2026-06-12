# Research: sources/linux/drivers/staging/most/video/video.c

## Purpose
Implements a MOST component that exposes synchronous or isochronous RX channels as read-only V4L2 MPEG capture devices.

## Important APIs/Data Structures
`struct most_video_dev` stores the MOST interface/channel, V4L2 device, video device, pending MBO list, wait queue, access counter, and lock state. `struct comp_fh` tracks per-file V4L2 handle state and the current read offset. File operations are open, release, read, poll, and `video_ioctl2`; ioctl handlers expose one MPEG capture format and one input.

## Control Flow
`comp_probe_channel()` rejects non-RX and non-sync/isoc channels, allocates `most_video_dev`, registers a `v4l2_device`, registers a `video_device`, and links it globally. Opening the device permits one client via `access_ref` and starts the MOST channel. RX completion queues MBOs and wakes readers. `read()` drains queued MBO payloads to userspace and returns MBOs to MOST. Close mutes late RX, flushes pending buffers, stops the channel, and releases the V4L2 file handle.

## Dependencies
Depends on MOST core, V4L2 device/video/fh/ioctl helpers, wait queues, spinlocks, and user-copy APIs.

## Integration Points
MOST core supplies RX MBOs. Userspace consumes `/dev/video*` with read/poll and V4L2 capability/format ioctls. Module init registers both the MOST component and configfs subsystem.

## Risks
Only one opener is supported. `mute` works around MOST core teardown behavior, so close/disconnect ordering is sensitive. The format is hardcoded to MPEG with minimal metadata. RX completion returns `-EIO` when muted without putting the MBO, relying on MOST core semantics to reclaim it.

## Test/Build Signals
Build needs V4L2 and MOST headers. Runtime validation should show `/dev/video*` creation after channel binding, `VIDIOC_QUERYCAP` reporting "MOST", nonblocking reads returning `-EAGAIN` before data, blocking reads waking on RX, and clean device removal on disconnect/module exit.
