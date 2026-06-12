# Research: sources/linux/drivers/media/platform/nxp/mx2_emmaprp.c

## Purpose

This file implements a legacy i.MX2 eMMa-PrP memory-to-memory V4L2 driver. The hardware reads YUYV input from memory, processes it through the PrP block, and writes YUV420 capture output through the V4L2 mem2mem framework.

## Important APIs/Data Structures

- `struct emmaprp_fmt` lists supported fourcc values and whether each is valid for capture or output.
- `struct emmaprp_q_data` stores per-queue width, height, sizeimage, and selected format.
- `struct emmaprp_dev` owns the V4L2 device, video device, mutex, IRQ lock, MMIO base, clocks, and M2M device.
- `struct emmaprp_ctx` owns per-file V4L2 file handle, M2M context, abort flag, and source/destination queue data.
- `emmaprp_ioctl_ops`, `emmaprp_qops`, `emmaprp_fops`, and `m2m_ops` connect V4L2 ioctls, vb2 queues, file operations, and mem2mem scheduling.

## Control Flow

- Probe obtains IPG/AHB clocks, maps the PrP MMIO resource, registers the V4L2 device, allocates/registers a video device, requests the hardware IRQ, and initializes the V4L2 M2M device.
- Open allocates a context, creates the M2M queues, enables clocks, assigns default source YUYV and destination YUV420 formats, and registers the file handle.
- Format ioctls validate capture/output roles, clamp dimensions with different alignment for YUV420 versus other formats, compute bytesperline and sizeimage, and reject changes while queues are busy.
- `emmaprp_device_run()` fetches next source and destination buffers, writes source and destination DMA addresses, frame sizes, interrupt enables, and control bits, then enables channel 2 output conversion.
- `emmaprp_irq()` clears interrupt status, detects bus/write errors, resets on corruption, copies timestamp/timecode metadata on completed buffers, completes both queued buffers, and finishes the M2M job.
- Release disables clocks, deletes the file handle, releases the M2M context, and frees per-file state.

## Dependencies

- Uses V4L2 mem2mem, vb2 DMA-contig, platform MMIO/IRQ, clocks, spinlocks, and basic V4L2 ioctl helpers.
- Hardware register definitions are local to the file; no separate header is used for PrP registers.

## Integration Points

- Registers a mem2mem `/dev/video*` node named `m2m-emmaprp` with `V4L2_CAP_VIDEO_M2M | V4L2_CAP_STREAMING`.
- Userspace interacts through single-planar V4L2 output/capture queues and M2M ioctls.
- The IRQ handler is the only normal completion path for hardware jobs.

## Risks

- Only one input and one output format are modeled; unsupported conversion combinations are intentionally rejected.
- `emmaprp_device_run()` returns without finishing the job if DMA addresses are missing, which can leave scheduling stuck.
- Clock enable/disable is tied to file open/release rather than stream lifetime, so multiple contexts need balanced clock handling.
- The listed source contains a duplicated `emmaprp_queue_setup()` parameter line and a malformed `MODULE_AUTHOR` string, which are build/review signals.

## Test/Build Signals

- Build should catch syntax problems in the queue setup signature and module metadata.
- Runtime tests should cover default open formats, format try/set alignment, MMAP/USERPTR/DMABUF queue paths, job abort, IRQ error handling, and successful YUYV-to-YUV420 buffer completion.
- Hardware tests should validate destination plane offsets for YUV420 and sizeimage calculations at min, max, and aligned dimensions.
