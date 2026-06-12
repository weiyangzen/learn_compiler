# Research: sources/linux/drivers/media/platform/raspberrypi/pisp_be/pisp_be.c

## Purpose
This file implements the Raspberry Pi PiSP Backend ISP V4L2 driver. It exposes multiple video and metadata nodes for main input, temporal denoise/stitch inputs, image outputs, temporal denoise/stitch outputs, and configuration metadata, then schedules complete multi-node jobs onto the PiSP BE hardware.

## Important APIs/data structures
`enum pispbe_node_ids` and `node_desc[]` define the eight V4L2 nodes and their queue directions. `struct pispbe_node` wraps each video device, media pad, vb2 queue, ready queue, format, and PiSP format descriptor. `struct pispbe_dev` owns shared MMIO, clock, V4L2/media devices, subdev, coherent config buffer area, job queue, IRQ counters, and hardware state. `struct pispbe_job_descriptor` stores the buffers, sanitized hardware DMA addresses, copied config pointer, tile address, and enable masks for one hardware job.

## Control flow
Probe maps registers, gets IRQ and clock resources, sets a 36-bit DMA mask, enables runtime PM, validates hardware version/state, initializes media/V4L2 devices and all nodes, allocates coherent config storage, and enables interrupts. Each queued config metadata buffer is copied into driver-owned coherent memory and validated. When any node queues a buffer or starts streaming, `pispbe_prepare_job()` checks that the required streaming nodes have buffers, pulls a coherent job set from ready queues, translates buffers to hardware addresses, sanitizes enables to avoid missing-buffer lockups, and appends the job. `pispbe_schedule()` submits the next descriptor if the hardware is idle.

The ISR reads batch counters, completes the running or queued job depending on start/done counter movement, timestamps and completes all buffers in a job, advances sequence numbers, and schedules another job when possible. Stop streaming cancels ready buffers, waits for buffers already owned by hardware, and frees queued job descriptors when all streams have stopped.

## Dependencies
The driver depends on Linux platform, IRQ, clock, MMIO, runtime PM, DMA coherent allocation, V4L2 device/ioctl/subdev/media-controller APIs, vb2 DMA-contig, and Raspberry Pi PiSP BE UAPI structures from `pisp_be_config.h`. It relies on the local `pisp_be_formats.h` table for format validation and plane sizing.

## Integration points
The platform driver binds to `"raspberrypi,pispbe"`. It registers a media device with one processing subdev and immutable links between the subdev and all video/meta nodes. User space integrates by configuring all participating queues, streaming at least the config and main input nodes, and passing `V4L2_META_FMT_RPI_BE_CFG` buffers containing PiSP tile/config data.

## Risks
The scheduling model must form complete jobs across independent queues; stopping one stream can leave partial buffer sets that are returned out of order. Config buffers are user-supplied but copied and partially sanitized; any missing validation can still cause hardware lockups, especially around Bayer/RGB enables and TDN/stitch dependencies. Hardware start/done counters can advance together, so ISR accounting must handle simultaneous start and finish cases. Runtime PM references are per-node stream operations and must remain balanced across multi-node streaming.

## Test/build signals
Build signals include `CONFIG_VIDEO_RASPBERRYPI_PISP_BE` with media controller, V4L2 subdev API, PM, and vb2 DMA-contig. Runtime signals include successful `"raspberrypi,pispbe"` probe, known HW version `0x02252700` masked by minor bits, registration of all eight video nodes and media links, valid format enumeration from `pisp_be_formats.h`, accepted config metadata buffers, job completion interrupts with increasing sequence numbers, and clean streamoff with no stuck hardware status.
