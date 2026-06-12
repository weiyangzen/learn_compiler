# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/cfe.c

## Purpose
This file is the main Raspberry Pi RP1 Camera Front End driver. It orchestrates the media graph, async sensor binding, CSI-2 DMA channels, optional PiSP Front End processing, V4L2 video/meta nodes, vb2 queues, interrupt handling, and runtime PM for camera capture.

## Important APIs/data structures
`enum node_ids` and `node_desc[]` define four CSI-2 capture channels and four FE nodes: two image outputs, stats capture, and config metadata output. `struct cfe_node` owns per-node format state, vb2 queue, DMA queue, current/next buffers, video device, pad, frame counters, and timestamps. `struct cfe_device` owns the platform resources, media/V4L2 devices, async notifier, source subdev, node state bitmap, CSI-2 helper device, FE helper device, stream mask, and job scheduling flags. Format helpers search the shared `formats[]` table from `cfe-fmts.h`.

## Control flow
Probe allocates `cfe_device`, maps CSI2 DMA, DPHY, MIPI config, and FE register windows, requests the IRQ, configures 64-bit DMA and vb2 segment size, initializes media/V4L2/debugfs/runtime PM, initializes the CSI2 and FE subdevs, registers the media device, and starts an async notifier for the remote sensor endpoint. Async completion registers all video/meta nodes, creates source-to-CSI2 links, CSI2-to-video links, CSI2-to-FE links, and FE-to/from-video links, then registers subdev nodes.

Streaming requires the media link for a node to be enabled. Start-streaming powers the device, starts the media pipeline, marks the node streaming, starts the relevant CSI2 channel and possibly the FE path, enables MIPI interrupts once all enabled nodes stream, reads source bus config and link frequency, starts DPHY/CSI2 RX, and enables remote source streams. Queued buffers are collected until all enabled nodes have one buffer; `cfe_prepare_next_job()` programs CSI2 buffers and FE job buffers/config. The top-level ISR dispatches to CSI2 and FE ISRs, reconciles SOF/EOF ordering, completes buffers, queues frame-sync events, and schedules the next job when all nodes have matching frame starts.

## Dependencies
The driver depends on V4L2 async/fwnode/subdev/media-controller APIs, vb2 DMA-contig, runtime PM, clocks, platform resources, debugfs, the local CSI2/DPHY/FE helpers, and Raspberry Pi PiSP FE config/statistics UAPI headers. It uses `cfe-trace.h` tracepoints and the shared format table in `cfe-fmts.h`.

## Integration points
The platform driver binds to `"raspberrypi,rp1-cfe"`. It integrates with a remote CSI-2 sensor through fwnode graph endpoints, `get_frame_desc`, `get_mbus_config`, link-frequency controls, and subdev stream enable/disable. User space controls routing and enabled links through the media controller, queues V4L2 video/meta buffers, and supplies FE config metadata when routing through the FE.

## Risks
The driver coordinates multiple nodes that must stream together; a missing buffer on one enabled node stalls job readiness. SOF/EOF ordering can be unusual, and the ISR contains explicit handling for simultaneous or missing frame-end cases. Link validation must keep node formats synchronized with subdev pad formats. The FE path requires the FE config node and exactly tracks which CSI2 channel feeds the FE. There is a likely fragile area in metadata size calculation where meta buffersize uses `f->fmt.pix.bytesperline`, so changes around metadata sizing need careful review.

## Test/build signals
Build requires `CONFIG_VIDEO_RP1_CFE` and the selected media, fwnode, and vb2 helpers. Runtime signals include successful registration of media device, CSI2 and pisp-fe subdevs, all eight video/meta nodes, valid async binding to one source subdev, media link enable notifications updating node state, successful stream-on only when all enabled nodes are streaming, valid frame-sync/source-change events, tracepoints during buffer scheduling/completion, and clean runtime PM clock enable/disable.
