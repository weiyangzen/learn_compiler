# Research: sources/linux/drivers/media/platform/nxp/imx7-media-csi.c

## Purpose

`imx7-media-csi.c` implements a V4L2 media-controller capture driver for the i.MX6UL/L, i.MX7, and i.MX8MQ CSI bridge. It exposes a CSI subdevice with sink/source pads and a capture video node backed by vb2 DMA-contiguous buffers. The driver configures CSI registers for parallel or CSI-2-fed input, manages double-buffered DMA capture, and binds asynchronously to an upstream media source.

## Important APIs/Data Structures

- `struct imx7_csi` is the main device state: MMIO base, IRQ, clock, media/V4L2 devices, async notifier, CSI subdev, capture video device, active formats, vb2 queue, ready queue, active framebuffer slots, underrun DMA buffer, streaming state, EOF synchronization, and SoC model.
- `struct imx7_csi_pixfmt` maps memory fourcc formats to compatible media-bus codes, bits-per-pixel, and YUV/RGB classification.
- `struct imx7_csi_vb2_buffer` wraps `vb2_v4l2_buffer` with a ready-list node.
- `struct imx7_csi_dma_buf` stores the coherent underrun buffer used when userspace has not supplied a frame.
- Register bit macros define CSI control/status fields for `CSICR1`, `CSICR2`, `CSICR3`, `CSISR`, image parameters, and `CSICR18`.
- Major operation tables are `imx7_csi_video_ioctl_ops`, `imx7_csi_video_qops`, `imx7_csi_video_fops`, `imx7_csi_subdev_ops`, `imx7_csi_internal_ops`, and async notifier ops.

## Control Flow

Probe allocates `imx7_csi`, gets the `mclk`, IRQ, MMIO registers, match-data model, requests the interrupt, initializes the media/V4L2/subdev infrastructure, registers the CSI subdev, and registers an async notifier for the remote endpoint on port 0.

Async bind records `src_sd` and creates an immutable enabled fwnode link from the source to the CSI sink pad. Subdev registration initializes and registers the capture video node, creates the CSI-to-video pad link, registers subdev nodes, and registers the media device.

The capture video node handles format enumeration, frame-size enumeration, get/try/set format, fixed compose selection, vb2 queue setup, buffer preparation, queueing, stream on/off, open, and release. `imx7_csi_video_validate_fmt()` checks that the active CSI source-pad format matches the capture node dimensions and YUV/RGB class.

Streaming starts from vb2 `start_streaming()`: it starts the media pipeline, calls the CSI subdev `s_stream(1)`, enables the upstream source, configures hardware, allocates an underrun buffer, primes FB1/FB2 DMA addresses, clears FIFOs, enables IRQ/DMA requests, and enables CSI hardware. Streaming stop reverses that path, waits for the last EOF with a timeout, disables DMA/IRQ/hardware, stops the source, returns active buffers, frees the underrun buffer, and stops the media pipeline.

The IRQ handler clears CSI status, performs error recovery for FIFO overflow and HRESP errors, refreshes DMA on address-change errors, tracks whether FB1 or FB2 completed, completes the active vb2 buffer, picks the next ready buffer or underrun buffer, updates the hardware framebuffer address, and signals the last-EOF completion during stream-off.

## Dependencies

- Linux platform, clock, completion, DMA mapping, IRQ, IO, list, mutex, spinlock, and device tree APIs.
- V4L2 media-controller, async notifier, subdev state, video-device, file-handle, ioctl, and pipeline APIs.
- vb2 core, V4L2 vb2 helpers, and `videobuf2-dma-contig`.
- Upstream media entities that expose a fwnode graph endpoint and support `s_stream`.

## Integration Points

- Device tree compatibles are `fsl,imx8mq-csi`, `fsl,imx7-csi`, and `fsl,imx6ul-csi`.
- The CSI subdev is a `MEDIA_ENT_F_VID_IF_BRIDGE` with sink/source pads and a capture video node linked to the source pad.
- Async notifier integration discovers the remote sensor, mux, or CSI-2 receiver and creates immutable media links.
- Link validation determines whether the input path is CSI-2 or parallel; CSI-2 paths program `CSICR18` data format fields differently.
- The video node advertises `V4L2_CAP_VIDEO_CAPTURE | V4L2_CAP_STREAMING | V4L2_CAP_IO_MC`.

## Risks

- Remove cleanup order calls `imx7_csi_media_cleanup()` before unregistering and cleaning the async notifier and subdev; lifetime assumptions should be reviewed carefully.
- `imx7_csi_notify_complete()` registers subdev nodes, and `imx7_csi_registered()` also registers subdev nodes later in the internal registration path; duplicated registration paths can be fragile.
- DMA fast-track logic is intentionally race-sensitive and depends on reading interrupt status while holding `irqlock`; regressions could drop or misattribute buffers.
- Stream-off waits up to `IMX7_CSI_VIDEO_EOF_TIMEOUT`; if hardware stops producing EOF, users see timeout warnings and buffers are returned through cleanup.
- The format list includes TODOs about restricting formats based on SoC integration, so invalid combinations may still be exposed on some topologies.
- The driver programs a single-plane vb2 buffer for all formats; userspace must honor the packed size and alignment requirements.

## Test/Build Signals

- Build requires V4L2, media-controller, async subdev, and vb2 DMA-contig support.
- Probe-time success includes clock/MMIO/IRQ acquisition, media device registration, subdev registration, async source binding, video node registration, and media device registration.
- Runtime validation should cover parallel and CSI-2 input paths, UYVY/YUYV 8-bit and 16-bit bus variants, raw Bayer formats, stream on/off, EOF timeout behavior, FIFO overflow recovery, underrun-buffer fallback, and media-graph format negotiation.
