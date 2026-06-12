# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_proc.c

## Purpose
This file implements the Sun6i ISP processor subdevice. It manages raw Bayer media-bus format negotiation, hardware frontend enable/configuration, streaming orchestration, IRQ enable/clear, async binding to CSI sources, media links, subdev registration, and cleanup.

## Important APIs/Data Structures
Important data includes `sun6i_isp_proc_formats`, `struct sun6i_isp_proc`, source descriptors for CSI0/CSI1, and async notifier connection structures declared in the proc header. Public functions include `sun6i_isp_proc_dimensions()`, `sun6i_isp_proc_format_find()`, `sun6i_isp_proc_setup()`, and `sun6i_isp_proc_cleanup()`.

## Control Flow
`s_stream(1)` resolves the connected CSI source, resumes runtime PM, clears interrupts, programs DMA tables and params/proc/capture load-table state, queues pending state with ready held, enables interrupts and frontend capture, then starts the upstream source. `s_stream(0)` disables IRQs, stops the upstream source, disables frontend registers, and releases PM. Async notifier setup discovers CSI endpoints, binds remote subdevs, and creates source-to-proc links.

## Dependencies
It depends on runtime PM, regmap, V4L2 subdev/fwnode/async APIs, media-controller links, local capture/params helpers, and ISP register macros.

## Integration Points
The proc subdev is the central media graph entity between external CSI input, params metadata node, and capture node. Capture start/stop calls its video `s_stream`, and the core probe registers it before capture/params nodes.

## Risks
Only one remote source may be connected for streaming; zero or multiple connected pads return an error. The default enabled source prefers CSI0, while CSI1 is enabled only if CSI0 is not expected. Format setup does not clamp dimensions in this file, so link validation and upstream formats are important.

## Test/Build Signals
Runtime signals include a registered subdev node, async binding to CSI endpoints, immutable links to params/capture nodes, successful raw Bayer format enumeration, PM resume on stream start, and frame interrupts once upstream streaming begins.
