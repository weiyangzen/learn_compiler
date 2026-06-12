# Research: sources/linux/drivers/media/platform/m2m-deinterlace.c

## Purpose
This file implements a V4L2 mem2mem deinterlacing device that uses DMAengine interleaved DMA transfers to weave sequential fields into interlaced output or line-double one field into progressive output.

## Important APIs/Data Structures
- `deinterlace_fmt` lists supported formats: `V4L2_PIX_FMT_YUV420` and `V4L2_PIX_FMT_YUYV`.
- `deinterlace_q_data` stores width, height, image size, selected format, and field for source or destination queue.
- `deinterlace_dev` owns V4L2/video-device state, busy flag, locks, DMA channel, and `v4l2_m2m_dev`.
- `deinterlace_ctx` owns a file handle, m2m context, abort flag, colorspace, DMA cookie, and reusable `dma_interleaved_template`.
- Operation enums describe the per-plane/per-field DMA templates used for YUV420 and YUYV.
- Callback tables include `deinterlace_ioctl_ops`, `deinterlace_qops`, `deinterlace_fops`, `m2m_ops`, and `deinterlace_pdrv`.

## Control Flow
Probe requests any DMA channel that advertises `DMA_INTERLEAVE`, registers the V4L2 device and video node, and initializes the mem2mem scheduler. Open allocates a context, initializes source and destination vb2 queues, allocates one interleaved DMA template, and attaches the file handle.

When both queues have buffers and the device is not busy, `deinterlace_device_run()` selects a sequence of DMA operations based on destination fourcc and field. Each operation fills source/destination addresses, frame count, chunk size, and inter-chunk gaps in the DMA template. The final operation installs `dma_callback()`, which removes both buffers, copies timestamp metadata, marks buffers done, clears busy, and finishes the mem2mem job.

## Dependencies
- V4L2 mem2mem, V4L2 device/ioctl, videobuf2 DMA-contig, platform driver, and DMAengine interleaved DMA APIs.
- The DMA device must implement `device_prep_interleaved_dma`.

## Integration Points
- User space sees one mem2mem video node with output and capture queues.
- The source queue accepts sequential top-bottom or bottom-top fields; the capture queue accepts interlaced top-bottom, interlaced bottom-top, or progressive field-none output.
- The driver relies on physical contiguous vb2 DMA addresses for both source and destination planes.

## Risks
- `q_data` is file-global rather than per-context, so concurrent opens can trample each other's negotiated formats.
- `queue_init()` appears to assign the destination default field into `q_data[V4L2_M2M_SRC]` instead of `q_data[V4L2_M2M_DST]`, which can leave capture default state inconsistent.
- `deinterlace_buf_prepare()` contains a duplicated `get_q_data()` assignment, harmless but a maintenance signal.
- DMA submission failures return from `deinterlace_issue_dma()` without always completing the mem2mem job, which can hang users if hardware prep fails mid-run.

## Test/Build Signals
- Build requires DMAengine, V4L2 mem2mem, and vb2 DMA-contig support.
- Runtime validation should cover all four documented conversions: `SEQ_TB` to `INTERLACED_TB`, `SEQ_TB` to `NONE`, `SEQ_BT` to `INTERLACED_BT`, and `SEQ_BT` to `NONE`.
- Stress tests should include multiple opens, unsupported field combinations, DMA prep failure injection, and stream-off while a job is active.
