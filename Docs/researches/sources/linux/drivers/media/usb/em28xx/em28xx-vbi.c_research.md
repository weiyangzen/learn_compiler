# Research: sources/linux/drivers/media/usb/em28xx/em28xx-vbi.c

## Purpose

This file implements the raw VBI videobuf2 queue operations for em28xx analog capture. It validates VBI buffer geometry, prepares payload sizes, queues active VBI buffers, and delegates shared analog streaming start/stop to `em28xx-video.c`.

## Important APIs/Data Structures

- `vbi_queue_setup()` computes one-plane buffer sizes from `v4l2->vbi_width * v4l2->vbi_height * 2` and enforces at least two queued buffers.
- `vbi_buffer_prepare()` validates a buffer plane and sets the VBI payload size.
- `vbi_buffer_queue()` stores the plane address/length into `struct em28xx_buffer` and appends it to `dev->vbiq.active` under `dev->slock`.
- `em28xx_vbi_qops` is the exported `vb2_ops` table used by the VBI video device.

## Control Flow

When userspace configures VBI buffers, vb2 calls `vbi_queue_setup()` to size allocations. Each queued buffer is prepared by `vbi_buffer_prepare()` and then linked onto the active VBI queue by `vbi_buffer_queue()`.

Streaming starts through `em28xx_start_analog_streaming()`, the same function used for analog video capture. Stop calls `em28xx_stop_vbi_streaming()`, which is implemented in the video file and releases active VBI buffers while respecting shared analog streaming users.

## Dependencies

- Includes `em28xx.h` for `struct em28xx`, `struct em28xx_v4l2`, `struct em28xx_buffer`, DMA queues, locks, and vb2 helpers.
- Includes `em28xx-v4l.h` for cross-file streaming prototypes and the exported VBI ops declaration.
- Relies on videobuf2 vmalloc-backed buffers and the active-queue processing performed by `em28xx-video.c` URB callbacks.

## Integration Points

- `em28xx-video.c` registers the VBI video device, assigns `em28xx_vbi_qops` to `v4l2->vb_vbiq`, and copies raw VBI bytes into buffers from `dev->vbiq`.
- Shares `dev->slock` and `dev->usb_ctl.vbi_buf` with the analog URB data path.
- VBI availability is determined outside this file by `em28xx_vbi_supported()`.

## Risks

- The VBI size calculation must match the values programmed into bridge VBI registers; otherwise URB copy logic may overrun or truncate VBI data.
- Queue operations append to `vbiq.active` under spinlock, so any future interaction with the URB callback must preserve the same locking discipline.
- Because start streaming is shared with video, VBI-only capture still powers and configures the analog path.

## Test/Build Signals

- Build success requires `em28xx_start_analog_streaming()`, `em28xx_stop_vbi_streaming()`, and `em28xx_vbi_qops` to link across files.
- Runtime signals include successful VBI device registration and `VIDIOC_G_FMT_VBI_CAP` values matching buffer payload sizes.
- Streaming tests should verify that queued VBI buffers complete and that stop marks pending buffers with an error state rather than leaking them.
