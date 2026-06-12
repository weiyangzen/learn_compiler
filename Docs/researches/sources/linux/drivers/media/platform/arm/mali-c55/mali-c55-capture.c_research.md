# Research: sources/linux/drivers/media/platform/arm/mali-c55/mali-c55-capture.c

## Purpose
`mali-c55-capture.c` implements the Mali-C55 full-resolution and downscale video capture nodes. It defines supported output pixel formats, validates links from resizer subdevices, manages vb2 capture queues, programs writer registers, tracks in-flight buffers, and registers/unregisters capture video devices.

## Important APIs/Data Structures
- `mali_c55_fmts[]` maps V4L2 fourcc formats to media-bus codes, raw/non-raw status, and writer register modes.
- `struct mali_c55_cap_dev` stores per-capture-node video device, vb2 queue, current format, register offset, resizer link, and input/processing buffer lists.
- `struct mali_c55_buffer` carries vb2 state, pending plane count, DMA addresses, and queue linkage.
- Exported helpers include `mali_c55_cap_dev_write()`, `mali_c55_format_is_raw()`, `mali_c55_set_next_buffer()`, `mali_c55_set_plane_done()`, `mali_c55_register_capture_devs()`, and `mali_c55_unregister_capture_devs()`.

## Control Flow
Registration initializes one full-resolution node and, if hardware capability says the downscale pipe exists, one downscale node. Each node gets a media sink pad, vb2 DMA-contig queue, default RGB565 format, V4L2 fops/ioctls, and a media link validator.

Userspace negotiates format through try/set/get/enum ioctls. `mali_c55_try_fmt()` clamps dimensions, aligns stride to 16 bytes, computes per-plane sizes, and folds component planes into one memory plane when needed. Streaming resumes runtime PM, starts the media pipeline, configures writer format registers, enables the capture writer with an initial queued buffer, enables the associated resizer, and starts the ISP once all required queues are streaming. IRQ handling in core calls `mali_c55_set_next_buffer()` on ISP start and `mali_c55_set_plane_done()` on per-plane DMA completion; the buffer is completed only after all configured planes are done.

## Dependencies
The file depends on V4L2 video-device/ioctl/event helpers, media entities, V4L2 subdev calls, videobuf2 DMA-contig, runtime PM, and register/context helpers from `mali-c55-common.h` and `mali-c55-registers.h`.

## Integration Points
- Resizer subdevices feed capture nodes through media links created in core.
- Core ISR calls `mali_c55_set_next_buffer()` and `mali_c55_set_plane_done()`.
- `mali_c55_pipeline_ready()` controls when capture, params, stats, and optional downscale queues collectively start the ISP.
- Capture writer register writes are offset by `MALI_C55_CAP_DEV_FR_REG_OFFSET` or `MALI_C55_CAP_DEV_DS_REG_OFFSET`.

## Risks
- The checked snapshot has duplicated lines in `mali_c55_cap_dev_return_buffers()` and `mali_c55_g_fmt_vid_cap_mplane()`. The duplicated function declaration is a compile blocker; duplicated `list_del()` can corrupt a list if it compiles after manual cleanup.
- `mali_c55_set_next_buffer()` unconditionally writes UV base and stride fields even for single-plane formats, so it relies on register harmlessness or valid `addrs[UV]`.
- Capture underflow disables frame write for the next frame but does not signal a user-visible error immediately.
- Link validation requires exact size and compatible mbus code; media graph users must configure upstream subdevs before streaming.
- Downscale RAW output is filtered out during enumeration, so graph routes that imply raw DS capture will fail negotiation.

## Test/Build Signals
No build was run for this report. Compile should catch duplicated declarations. Runtime signals should include format enumeration by mbus code, link validation failure and success, vb2 queue setup sizes, stream-on sequencing with params/stats queues, buffer completion after Y and UV interrupts, single-plane GREY behavior, downscale capability gating, and stream-off returning queued/processing buffers.
