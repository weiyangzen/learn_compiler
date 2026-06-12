# Research: sources/linux/drivers/media/usb/au0828/au0828-vbi.c

## Purpose
This file provides the videobuf2 queue operations for AU0828 raw VBI capture.

## Important APIs/data structures
The exported object is `au0828_vbi_qops`. Helper functions are `vbi_queue_setup()`, `vbi_buffer_prepare()`, and `vbi_buffer_queue()`. It uses `struct au0828_buffer` and the device's `vbi_width`, `vbi_height`, `vbiq`, and spinlock.

## Control flow
Queue setup reports a single plane sized as `vbi_width * vbi_height * 2`. Buffer preparation validates plane capacity and sets payload size. Queued VBI buffers are added to `dev->vbiq.active`. Streaming is delegated to the shared analog isochronous engine through `au0828_start_analog_streaming()` and stopped through `au0828_stop_vbi_streaming()`.

## Dependencies
The file depends on videobuf2, V4L2 media-source queue preparation, and shared analog streaming code in `au0828-video.c`.

## Integration points
`au0828-video.c` assigns these ops to `dev->vb_vbiq` during analog registration. The isochronous copy path fills queued VBI buffers before video payload data.

## Risks
The VBI queue shares the same USB isochronous engine and `streaming_users` counter as video capture, so stop/start behavior must remain coordinated. Incorrect VBI dimensions produce buffer-size mismatches and truncated data.

## Test/build signals
Runtime signals include successful VBI device registration, `VIDIOC_G_FMT_VBI_CAP` sizes matching queue setup, VBI streaming start, and buffers completing through vb2.
