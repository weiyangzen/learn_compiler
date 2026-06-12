# Research: sources/linux/drivers/media/platform/ti/vpe/vip.c

## Purpose

`vip.c` implements the TI DRA7 Video Input Port capture driver. It registers V4L2 capture video nodes for VIP ports discovered from the device tree, negotiates media-bus and pixel formats with async-bound sensor subdevices, configures parser/scaler/CSC data paths, builds VPDMA descriptor lists, and drives capture buffers through videobuf2.

## Important APIs/Data Structures

- `vip_formats[]` maps V4L2 fourcc formats to media-bus codes, coplanar layout, and VPDMA data formats from `vpdma_yuv_fmts`, `vpdma_rgb_fmts`, and `vpdma_raw_fmts`.
- `struct vip_srce_info` and `srce_info[]` translate logical VIP sources such as luma, chroma, RGB, multiplexed video, and ancillary channels into VPDMA channel bases.
- `struct vip_mmr_adb` is the shadow register address/data block used for scaler and CSC configuration descriptors.
- V4L2 entry points are collected in `vip_ioctl_ops`, `vip_fops`, and `vip_video_qops`.
- Per-device, port, and stream state is defined in `vip.h`: `struct vip_shared`, `struct vip_dev`, `struct vip_port`, `struct vip_stream`, and `struct vip_buffer`.
- VPDMA helpers used heavily here include `vpdma_create_desc_list`, `vpdma_add_cfd_adb`, `vpdma_rawchan_add_out_dtd`, `vpdma_update_dma_addr`, `vpdma_submit_descs`, `vpdma_list_cleanup`, and hardware-list allocation helpers.

## Control Flow

- Probe begins in `vip_probe()`: it verifies graph endpoints, coerces 32-bit DMA, maps the VIP base, checks the PID function, registers a shared `v4l2_device`, creates both slices via `vip_probe_slice()`, initializes shared VPDMA state, and requests `vpdma-1b8.bin`.
- Firmware completion calls `vip_vpdma_fw_cb()`, which continues into `vip_probe_complete()`. That routine reads the `ti,ctrl-module` syscon phandle, scans endpoint registers, allocates the corresponding slice/port, and registers a V4L2 async notifier for each remote subdevice.
- `vip_async_bound()` accepts the first subdevice per port and calls `vip_create_streams()`, which enumerates subdevice media-bus codes, filters unsupported conversions, and creates a capture stream/video node.
- Opening the video node runs `vip_open()`. The first file handle initializes stream hardware state through `vip_init_stream()`, which initializes the port, allocates scaler coefficient/MMR buffers, calculates default format size, and creates the stream descriptor list.
- Format negotiation flows through `vip_try_fmt_vid_cap()` and `vip_s_fmt_vid_cap()`. It selects a supported active format, consults subdevice frame sizes, decides whether scaler/CSC resources are needed, updates the subdevice active format, and stores stream dimensions, stride, field mode, crop, and current format.
- Streaming starts in `vip_start_streaming()`: it pushes scaler/CSC config descriptors if needed, programs the VIP data path and parser, starts the remote subdevice, populates a reusable VPDMA descriptor list, preloads the VPDMA FIFO with real buffers, enables IRQs, posts the next buffer, and enables the parser.
- IRQ handling in `vip_irq()` processes parser faults and VPDMA list-complete events. Completed buffers are timestamped and returned, then `vip_schedule_next_buffer()` posts either a queued user buffer or a drop buffer.
- Parser overflow recovery is deferred to `vip_overflow_recovery_work()`, which disables IRQs, stops and resets the parser, resets downstream modules, aborts VPDMA channels, reloads scaler/list state, and retries up to five recoveries.
- Release and remove paths tear down V4L2/vb2 state, free VPDMA descriptor buffers, release scaler/CSC ownership, unregister async notifiers, and disable runtime PM.

## Dependencies

- Linux media/V4L2 frameworks: `v4l2_device`, `video_device`, V4L2 ioctls, async notifier, fwnode endpoint parsing, media-bus formats, and subdevice pad/video calls.
- videobuf2 with contiguous DMA memory through `vb2_dma_contig_memops`.
- TI helper blocks from `vpdma.h`, `vpdma_priv.h`, `sc.h`, and `csc.h`.
- Device tree graph endpoints, `ti,ctrl-module` syscon/regmap fields, platform IRQs, runtime PM, and memory-mapped VIP/VPDMA registers.
- Firmware `vpdma-1b8.bin`, loaded asynchronously before final stream/device registration work.

## Integration Points

- User space sees standard V4L2 capture devices with `VIDIOC_QUERYCAP`, input/std ioctls, format/frame-size/frame-interval enumeration, selection/crop controls, vb2 buffer ioctls, and stream on/off.
- Sensor or decoder subdevices integrate through async fwnode matching and subdevice operations such as `enum_mbus_code`, `enum_frame_size`, `get_fmt`, `set_fmt`, `g_frame_interval`, `s_stream`, and std/parm calls.
- The VIP parser, scaler, CSC, and data-path muxes are configured through direct register writes and VPDMA ADB configuration descriptors.
- VPDMA list ownership ties hardware list numbers to `struct vip_stream` with `vpdma_hwlist_alloc()` so IRQs can map list completions back to the stream.

## Risks

- `vip_stop_streaming()` calls `return_buffers()` and then has descriptor unmap/reset statements after it; those statements are unreachable, so descriptor cleanup depends on other paths such as release or recovery.
- Resource ownership is per-slice and per-port. Mismanaging `sc_assigned` or `csc_assigned` can allow conflicting scaler/CSC use between ports.
- Format handling is constrained by VPDMA stride alignment and special RAW8 width halving; mistakes can make the parser collect too many pixels or overrun the capture buffer.
- VPDMA descriptor reuse depends on `stream->write_desc` pointing at the hardware write-back descriptor area and on correct map/unmap ordering before modifying descriptors.
- Overflow recovery touches parser, VIP reset bits, VPDMA abort descriptors, IRQ state, and buffer queues; incomplete recovery can leave a stream disabled or buffers stranded.
- The probe completion is firmware-callback driven. Missing firmware prevents endpoint registration and video-node creation.

## Test/Build Signals

- Build signal: this file needs the TI VPE/VIP support objects and headers to compile, especially `vip.h`, `vpdma.h`, `vpdma_priv.h`, `sc.h`, and `csc.h`.
- Probe signal: logs should show a valid VIP PID function, successful VPDMA firmware loading, async subdevice binding, and video device registration.
- Runtime signal: `VIDIOC_ENUM_FMT`, `VIDIOC_TRY_FMT`, `VIDIOC_S_FMT`, `REQBUFS`, `QBUF`, and `STREAMON` should exercise format negotiation, descriptor creation, IRQ posting, and buffer completion.
- Failure signal: repeated parser FIFO overflow logs or "num_recovery limit exceeded" indicate parser/VPDMA recovery problems; "Timed out loading VPDMA list fifo" indicates VPDMA list execution problems.
