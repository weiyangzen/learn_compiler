# Research: sources/linux/drivers/media/platform/nxp/imx-pxp.c

## Purpose

`imx-pxp.c` implements the V4L2 memory-to-memory driver for the NXP/Freescale Pixel Pipeline (PXP) block on i.MX6ULL and i.MX7D-class SoCs. It exposes a `/dev/video*` M2M node that accepts one output buffer and one capture buffer, then programs PXP hardware to scale, rotate, flip, convert color spaces, and write the processed frame.

## Important APIs/Data Structures

- `struct pxp_dev` is the per-device state: V4L2/video/media devices, clock, MMIO-backed regmap, platform data, global mutex, IRQ lock, and `v4l2_m2m_dev`.
- `struct pxp_ctx` is the per-filehandle state: V4L2 file handle, control handler, operation mode, alpha/rotation, colorimetry, and source/destination `pxp_q_data`.
- `struct pxp_q_data` stores queue format parameters: width, height, bytesperline, sizeimage, sequence, `pxp_fmt`, YCbCr encoding, and quantization.
- `struct pxp_fmt` and `formats[]` define supported V4L2 fourccs, bit depth, and whether each format can be source, destination, or both.
- `struct pxp_pdata` supplies SoC-specific data path programming through `data_path_ctrl0()`.
- Main V4L2 entry points are `pxp_ioctl_ops`, `pxp_fops`, `pxp_qops`, and `m2m_ops`.
- Hardware helpers include `pxp_read()`, `pxp_write()`, pixel-format-to-register mapping helpers, `pxp_setup_csc()`, `pxp_set_data_path()`, `pxp_start()`, and `pxp_soft_reset()`.

## Control Flow

Probe allocates `pxp_dev`, gets the `axi` clock, maps registers through `devm_platform_ioremap_resource()`, builds a regmap, requests the IRQ, enables the clock, resets the block, registers the V4L2 device, initializes the mem2mem engine, registers the video node, and optionally registers a media-controller representation.

Open allocates `pxp_ctx`, initializes controls (`HFLIP`, `VFLIP`, `ROTATE`, `ALPHA_COMPONENT`), seeds default 640x480 formats, creates source and destination vb2 queues through `v4l2_m2m_ctx_init()`, and adds the V4L2 file handle. Release tears those objects down.

Format ioctls enumerate supported capture/output formats, clamp dimensions to 8x8-aligned bounds, compute payload sizes, propagate output colorimetry to capture when no conversion is possible, and reject format changes while queues are busy. vb2 queue setup validates one-plane DMA-contiguous buffers. Queued buffers are handed to the V4L2 M2M scheduler.

When the scheduler calls `pxp_device_run()`, `pxp_start()` pulls the next source/destination buffers, copies timestamp/field/sequence metadata, computes source and destination DMA addresses, programs output registers, processed-surface registers, scaling factors, chroma plane offsets, CSC coefficients, LUT bypass, data path muxing, IRQ masks, and finally sets enable bits. `pxp_irq_handler()` handles completion by clearing `IRQ0`, marking both buffers done, and finishing the M2M job.

## Dependencies

- Linux platform, clock, IRQ, DMA, regmap, and module APIs.
- V4L2 core, controls, ioctl, events, media controller, mem2mem framework, and `videobuf2-dma-contig`.
- Hardware register definitions from `imx-pxp.h`.
- Device tree match data for `fsl,imx6ull-pxp` and `fsl,imx7d-pxp`.

## Integration Points

- Registers as platform driver `pxp` and publishes V4L2 M2M capabilities through `V4L2_CAP_VIDEO_M2M | V4L2_CAP_STREAMING`.
- Uses `v4l2_m2m_init()`/`v4l2_m2m_ctx_init()` to integrate with generic M2M scheduling and buffer ioctls.
- Under `CONFIG_MEDIA_CONTROLLER`, creates a media entity with `MEDIA_ENT_F_PROC_VIDEO_PIXEL_FORMATTER`.
- SoC differentiation is isolated to `pxp_imx6ull_data_path_ctrl0()` and `pxp_imx7d_data_path_ctrl0()`.
- All hardware bit names come from the companion generated-style register header.

## Risks

- `pxp_device_run()` ignores the return value from `pxp_start()`. If DMA address lookup or programming fails, the job may not be completed or errored immediately.
- Scaling code divides by `dst_width - 1` and `dst_height - 1` in non-decimation paths. Current format minimums are 8, so the ioctl path protects this, but direct internal misuse would be unsafe.
- `pxp_job_abort()` only sets `ctx->aborting`, but the IRQ handler does not test that flag in this file, so abort behavior relies on later completion rather than immediate hardware cancellation.
- Multi-planar formats are represented as offsets in a single vb2 plane. That matches the driver design but depends on userspace allocating contiguous payloads of the computed packed size.
- Color conversion tables are extensive and hand-coded; regressions in colorimetry mapping would be visible as image fidelity failures rather than simple build errors.

## Test/Build Signals

- Build is controlled by the parent NXP media Kconfig/Makefile entry for the PXP driver and requires the V4L2 M2M and vb2 DMA-contig stack.
- Probe-time signals include successful clock acquisition, MMIO/regmap setup, IRQ registration, soft reset, V4L2 registration, and video node registration.
- Runtime test signals are successful `VIDIOC_*FMT`, MMAP/DMABUF queueing, stream on/off on both M2M queues, IRQ completion, and correct buffer metadata propagation.
- Hardware validation should cover RGB/YUV conversions, planar/semi-planar sources, rotation by 90/180/270 degrees, flips, alpha output, scaling down/up, and media-controller registration when enabled.
