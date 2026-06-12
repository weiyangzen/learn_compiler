# Research: sources/linux/drivers/media/usb/uvc/uvc_metadata.c

## Purpose
This file implements UVC metadata capture device support. It exposes per-stream metadata through a V4L2 meta-capture node, negotiates supported metadata formats, and detects Microsoft UVC 1.5 extension-unit metadata support.

## Important APIs/data structures
The V4L2 surface is `uvc_meta_ioctl_ops` and `uvc_meta_fops`. `uvc_meta_register()` initializes a stream's metadata format and buffer size, then registers a metadata video device. `uvc_meta_init()` detects and records device-wide supported metadata formats in `dev->meta_formats` and `dev->nmeta_formats`. Metadata state lives in `stream->meta`, including `format`, `buffersize`, and `queue`.

## Control flow
`uvc_meta_init()` first calls `uvc_meta_detect_msxu()`, which finds the Microsoft extension unit GUID, checks whether metadata is already enabled, queries maximum metadata support, and attempts to enable metadata with SET_CUR. It then always adds `V4L2_META_FMT_UVC`, optionally adds a device-info metadata format, and optionally adds `V4L2_META_FMT_UVC_MSXU_1_5`. `uvc_meta_register()` sets defaults and calls `uvc_register_video_device()` with `V4L2_BUF_TYPE_META_CAPTURE`. Format ioctls validate the queue type, choose a supported dataformat, clamp buffer size to at least `UVC_METADATA_BUF_MIN_SIZE`, and reject set-format changes while the metadata queue is busy.

## Dependencies
The file depends on V4L2 meta-format ioctls, videobuf2 queue operations, Linux USB/UVC constants, and UVC driver helpers from `uvcvideo.h`, especially `uvc_query_ctrl()` and `uvc_register_video_device()`.

## Integration points
`uvc_driver.c` calls metadata initialization during probe and registers metadata nodes for streams. Metadata queues use the generic UVC queue implementation in `uvc_queue.c`. UVC video streaming code fills metadata buffers while video streaming is active.

## Risks
MSXU detection performs control writes during initialization and treats most query failures as "not supported" rather than fatal. New metadata formats require updating `UVC_MAX_META_DATA_FORMATS`, as noted in the file. Metadata format changes are blocked only when the vb2 queue is busy, so callers must preserve that guard. Metadata delivery depends on video streaming; metadata queues alone do not start the device.

## Test/build signals
Build signals include compilation with V4L2 meta capture support and the UVC queue/register helpers. Runtime signals include metadata video nodes exposing `V4L2_META_FMT_UVC`, optional RealSense or MSXU formats, correct `VIDIOC_G/S/TRY_FMT_META_CAP`, successful metadata buffer allocation, and metadata buffers arriving while the paired video stream runs.
