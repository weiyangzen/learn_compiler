# Research: sources/linux/drivers/media/platform/st/stm32/stm32-dcmi.c

## Purpose
This file implements the STM32 Digital Camera Memory Interface capture driver. It exposes a V4L2 video-capture node, connects to an upstream parallel or BT.656 camera/bridge subdevice through the media graph, negotiates formats and crop selection, captures frames through DMA or DMA-to-SRAM-to-MDMA chaining, and handles DCMI frame/overrun/error interrupts.

## Important APIs and Data Structures
- DCMI register macros describe control, status, interrupt, embedded-sync, crop, data, and ID registers.
- `struct dcmi_format` maps V4L2 pixel formats to media-bus codes and bytes per pixel.
- `struct dcmi_buf` wraps a vb2 buffer with prepared scatterlists, DMA/MDMA descriptors, size, and queue list node.
- `struct stm32_dcmi` stores hardware resources, media/V4L2/video state, upstream subdevices, negotiated formats/frame sizes/bounds, vb2 queue, bus config, DMA/MDMA channels, SRAM buffer, state machine, counters, and media pipeline.
- `dcmi_video_qops` defines vb2 capture queue behavior, including DMA descriptor preparation and stream start/stop.
- `dcmi_ioctl_ops` exposes capture format, selection/crop, input, frame size/interval, stream parameter, and vb2 ioctls.

## Control Flow
Probe parses the endpoint and rejects CSI-2 input, validates BT.656 bus width, maps registers, gets `mclk`, requests DMA and optional MDMA channels, optionally allocates an SRAM pool for DMA/MDMA chaining, initializes media/V4L2/video/vb2 state, registers the video node, registers an async notifier, resets hardware, and enables runtime PM. When the graph completes, it finds the real source subdevice by walking upstream, imports its control handler, enumerates compatible bus formats/frame sizes, gets crop bounds, sets a default format, and requests the DCMI IRQ.

Open powers the source subdevice for the first file handle and re-applies the current format. `TRY_FMT` chooses a supported sensor format, clamps dimensions, optionally chooses an outer sensor frame size for crop, calls the source `set_fmt` in try state, and computes bytesperline/sizeimage. `S_FMT` propagates the active format through the media pipeline. Selection ioctls manage DCMI hardware crop unless JPEG or unsupported bus constraints disable it.

On stream start, the driver resumes PM, starts the media pipeline and source stream, programs bus width/polarities/BT.656 embedded sync, crop, enables DCMI, initializes counters, starts DMA on the first queued buffer or waits for a buffer, and enables frame/overrun/error interrupts. The IRQ callback snapshots/clears MIS flags and wakes the thread. The IRQ thread handles overruns by stopping capture and restarting, processes frame completion by querying DMA residue, completes the active buffer, terminates DMA descriptors, and restarts capture on the next queued buffer. Stop streaming stops the source and pipeline, disables interrupts/DCMI, returns queued buffers as errors, terminates DMA/MDMA, drops PM, and reports counters.

## Dependencies
The driver depends on V4L2 core/ioctls/controls/events, media controller, V4L2 fwnode and subdev APIs, videobuf2 DMA-contig, DMAengine, optional MDMA/SRAM genalloc support, clocks, reset, runtime PM, pinctrl PM states, OF graph parsing, and DCMI platform resources. It matches `st,stm32-dcmi`.

## Integration Points
The video node is a sink media entity linked immutably to an upstream camera/bridge. It forwards stream parameter and frame interval queries to the source subdevice, uses the source control handler, and propagates formats through any intermediate subdevices in the pipeline. DMA reads from the DCMI data register into vb2 capture buffers, optionally via SRAM and MDMA for chained transfers.

## Risks
The driver has many asynchronous boundaries: IRQ thread, vb2 queue operations, DMA callbacks/residue checks, and media pipeline state share state under `irqlock` and `lock`. MDMA chaining depends on a valid SRAM pool and correct descriptor residue handling; errors can affect bytesused accounting. Overrun recovery restarts capture but only increments hard errors after a threshold, so intermittent data loss may appear as completed streams with warnings. Format discovery depends on upstream subdev enumeration; no compatible mbus code prevents registration completion. Crop logic interacts with sensor discrete sizes and JPEG/BT.656 exclusions.

## Test and Build Signals
`CONFIG_VIDEO_STM32_DCMI` builds `stm32-dcmi.o`. Runtime signals include probe and video-node registration, async graph completion, supported format enumeration derived from the sensor, successful default format setup, valid DMA/optional MDMA descriptor preparation, streaming with at least two queued buffers, increasing sequence numbers and bytesused, clean streamoff, and no warnings for overrun/error counters under expected sensor bandwidth.
