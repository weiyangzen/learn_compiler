# Research: sources/linux/drivers/media/usb/cx231xx/cx231xx-vbi.c

## Purpose

`cx231xx-vbi.c` implements raw VBI capture support for cx231xx USB capture devices. It connects the V4L2/videobuf2 VBI queue to USB bulk URBs, parses BT.656-style VBI SAV markers, copies VBI lines into queued vb2 buffers, and starts/stops the hardware VBI capture path.

## Important APIs/Data Structures

- `struct vb2_ops cx231xx_vbi_qops` is the exported queue operations table used when `cx231xx-video.c` initializes `dev->vbiq`.
- `cx231xx_init_vbi_isoc()` allocates VBI bulk URBs and transfer buffers, initializes `dev->vbi_mode.vidq`, submits URBs, and calls `cx231xx_capture_start(dev, 1, Vbi)`.
- `cx231xx_uninit_vbi_isoc()` kills/unlinks URBs, frees buffers, resets bulk state, and calls `cx231xx_capture_start(dev, 0, Vbi)`.
- `cx231xx_get_vbi_line()`, `cx231xx_copy_vbi_line()`, `cx231xx_do_vbi_copy()`, `cx231xx_reset_vbi_buffer()`, and `cx231xx_is_vbi_buffer_done()` form the VBI line-copy state machine.
- `struct cx231xx_dmaqueue` tracks `active` buffers, `partial_buf`, `last_sav`, `current_field`, line position, line count, and sequence.
- `dev->vbi_mode.bulk_ctl.buf` is the current destination `struct cx231xx_buffer`.

## Control Flow

VBI streaming starts through vb2 `start_streaming`, which clears the sequence and calls `cx231xx_init_vbi_isoc()` with `cx231xx_isoc_vbi_copy()` as the copy callback. Initialization first uninitializes old URBs, clears endpoint halt, initializes DMA queue counters for PAL/NTSC VBI line counts, allocates arrays and bulk URBs, submits all URBs, and enables VBI capture.

Each URB completion enters `cx231xx_irq_vbi_callback()`. It ignores expected teardown statuses, locks `dev->vbi_mode.slock`, calls the configured bulk copy routine, unlocks, resets URB status, and resubmits the URB atomically.

`cx231xx_isoc_vbi_copy()` parses the URB transfer buffer. It handles a saved partial line or an SAV/EAV pattern crossing the previous buffer boundary, then repeatedly calls the shared `cx231xx_find_next_SAV_EAV()` helper from the video file. VBI SAV codes select field 1 or field 2 in `cx231xx_get_vbi_line()`, and `cx231xx_copy_vbi_line()` copies data until both fields have the configured number of VBI lines. Completed buffers are timestamped, sequenced, removed from the active list, and returned with `VB2_BUF_STATE_DONE`.

Stopping via vb2 calls `return_all_buffers(..., VB2_BUF_STATE_ERROR)`. Full URB teardown is done by `cx231xx_uninit_vbi_isoc()`, which is also called before a new initialization.

## Dependencies

- Includes `cx231xx.h` for device, queue, USB, and control helper declarations.
- Includes `cx231xx-vbi.h` for VBI constants and function prototypes.
- Uses V4L2/vb2 APIs, USB URB APIs, Linux list/spinlock/mutex infrastructure, and media tuner headers.
- Depends on parsing helpers `cx231xx_find_boundary_SAV_EAV()` and `cx231xx_find_next_SAV_EAV()` implemented in `cx231xx-video.c`.
- Depends on `cx231xx_capture_start()` and USB endpoint metadata from the broader cx231xx core.

## Integration Points

- `cx231xx_register_analog_devices()` installs `cx231xx_vbi_qops` into `dev->vbiq` and registers the VBI video device.
- `cx231xx_close()` invokes `cx231xx_uninit_vbi_isoc()` when closing VBI devices, then resets the VANC/HANC alternate setting.
- The VBI format ioctls in `cx231xx-video.c` advertise the same PAL/NTSC line counts defined in `cx231xx-vbi.h` and used here.
- Stream data comes from `dev->vbi_mode.end_point_addr` and `dev->vbi_mode.alt_max_pkt_size[0]`.

## Risks

- `memcpy(dma_q->partial_buf, p_buffer + buffer_size - 4, 4)` assumes `buffer_size >= 4`; this file only checks `buffer_size > 0`, so very short URBs could underflow the pointer.
- The function names say `isoc`, but VBI uses bulk URBs; this mismatch can confuse future maintenance.
- Queue state and current buffer are protected by `vbi_mode.slock` in callback and queue operations, so any new code must preserve that locking discipline.
- If no active buffer exists, line accounting continues and data is dropped until a buffer is queued.
- PAL/NTSC VBI size calculations depend on `dev->width` and `dev->norm`; changing format or standard while streaming would be unsafe and must remain blocked by upper layers.

## Test/Build Signals

- Build coverage should ensure `cx231xx_vbi_qops` and exported VBI symbols link with `cx231xx-video.c`.
- Runtime signals include successful `/dev/vbi*` registration, `VIDIOC_G_FMT_VBI_CAP` reporting expected line counts, `STREAMON` submitting URBs, and `DQBUF` returning monotonically sequenced VBI buffers.
- Error-path testing should cover no queued buffers, disconnect during streaming, URB submit failure, and close while VBI streaming is active.
