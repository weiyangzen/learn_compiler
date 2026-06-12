# Research: sources/linux/drivers/media/pci/zoran/zoran_driver.c

## Purpose
This file implements the V4L2 user-facing driver logic for Zoran devices: format enumeration/negotiation, standard/input/crop ioctls, video device template, VB2 queue setup, buffer queuing, raw buffer programming, and streaming start/stop for raw and MJPEG modes.

## Important APIs/Data Structures
`zoran_formats[]` lists raw RGB/YUV capture formats and hardware-encoded MJPEG. `zoran_ioctl_ops` maps V4L2 ioctls to local helpers. `zoran_template` defines file operations, ioctl operations, release hook, and supported TV norms. `zr_video_qops` provides VB2 queue callbacks. The queue uses `struct zr_buffer` and `struct zoran` fields `queued_bufs`, `inuse`, `map_mode`, `running`, `buffer_size`, and JPEG/raw settings.

## Control Flow
Raw format ioctls select `ZORAN_MAP_MODE_RAW` and update `v4l_settings`. MJPEG format ioctls compute decimation, field layout, crop defaults, and buffer size through `zoran_check_jpg_settings()`. `zr_vb2_start_streaming()` resets hardware and initializes either JPEG mode (`ZORAN_MAP_MODE_JPG_REC`/`JPG_PLAY`) or raw memory grab mode, enables interrupts, and starts feeding buffers. `zr_vb2_stop_streaming()` disables interrupts, idles JPEG, stops memory grab, returns in-use/queued buffers with error, and restores raw map mode.

## Dependencies
It depends on V4L2 ioctl/event helpers, VB2 DMA-contig memory ops, PCI DMA addresses, hardware helpers in `zoran_device.c`, shared settings in `zoran.h`, and validation/default helpers in `zoran_card.c`.

## Integration Points
`zoran_card.c` registers `zoran_template` and calls `zoran_queue_init()`. `zoran_device.c` calls `zr_set_buf()` from the raw IRQ path. Userspace interacts through standard V4L2 buffer and format ioctls.

## Risks
The comments note output is disabled temporarily because accepted JPEG data is picky, while the code still uses output-style mode names internally. TRY_FMT currently returns `-EINVAL` for unknown raw pixel formats, with TODO comments noting non-ideal behavior. Mode selection is stored in `map_mode`, so format ioctls affect later streaming behavior.

## Test/Build Signals
Runtime signals include correct format enumeration, raw and MJPEG `S_FMT`/`TRY_FMT` behavior, minimum nine queued VB2 buffers, successful DMA-contig address programming, frame completion from IRQ, and all queued/in-use buffers returned on stop.
