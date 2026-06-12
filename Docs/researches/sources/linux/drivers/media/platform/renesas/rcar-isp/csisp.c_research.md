# Research: sources/linux/drivers/media/platform/renesas/rcar-isp/csisp.c

## Purpose
This file implements the Renesas R-Car ISP channel selector as a V4L2 subdevice. It receives a CSI-2 stream from one of two CSI inputs, configures datatype and virtual-channel filtering, exposes one sink and eight source pads, and forwards the stream toward VIN instances through the media graph.

## Important APIs/data structures
- `struct rcar_isp_format` and `rcar_isp_formats[]` map media bus codes to MIPI CSI-2 datatypes and ISP processing-mode values.
- `enum rcar_isp_input` selects CSI input 0 or 1 based on the connected endpoint id.
- `enum rcar_isp_pads` defines one sink pad plus eight source pads.
- `struct rcar_isp` stores device resources, channel-selector MMIO base, reset control, input selection, V4L2 subdevice, pads, async notifier, remote subdevice, remote pad, and stream count.
- `risp_enable_streams()`, `risp_disable_streams()`, and `risp_set_pad_format()` provide subdevice pad operations.
- `risp_parse_dt()`, `risp_notify_bound()`, and `risp_notify_unbind()` connect the upstream CSI-2 source through the V4L2 async framework.

## Control flow
Probe allocates `struct rcar_isp`, maps the channel-selector register block, gets reset control, enables runtime PM, parses the first available endpoint on port 0 ids 0 or 1, registers an async notifier for the remote endpoint, initializes the V4L2 subdevice and media pads, finalizes state, and registers the subdevice. Binding creates an immutable upstream link to the sink pad.

Streaming starts on the first enabled source stream. `risp_start()` validates the sink pad format, powers the block via runtime PM and reset deassertion, selects CSI input, programs virtual-channel filters for channels 4 through 7, programs datatype processing mode for all four VCs, writes `ISPSTART_START`, and then enables stream 0 on the upstream remote. Stopping disables the upstream stream, writes `ISPSTART_STOP`, asserts reset, and drops runtime PM. Format setting is sink-driven and propagates the same frame format to every source pad.

## Dependencies
The implementation depends on platform devices, runtime PM, reset controls, OF/fwnode graph parsing, V4L2 subdev state and streams APIs, V4L2 async notifier support, media pads/links, MIPI CSI-2 datatype constants, and MMIO accessors.

## Integration points
The driver binds to `renesas,r8a779a0-isp`, `renesas,r8a779g0-isp`, and legacy `renesas,rcar-gen4-isp` compatibles. Upstream it expects an R-Car CSI-2 subdevice connected through the device-tree graph. Downstream VIN group logic creates immutable ISP-to-VIN links using the ISP source pads, with source slot and pad index derived from VIN ids.

## Risks
The driver assumes a single active stream mask of `1` and propagates one format to all pads, so per-output format or stream work would require redesign. Incorrect endpoint id selects the wrong CSI input. Datatype/procmode mappings are central to correct capture; unsupported bus codes are coerced during format negotiation but rejected if active state is inconsistent at stream start. Power-on failure paths must keep runtime PM and reset balanced.

## Test/build signals
Build signals come from `CONFIG_VIDEO_RCAR_ISP` compiling `csisp.o`. Runtime signals include successful probe resource mapping, "Using CSI-2 input" logging, async binding to CSI-2, media graph links from CSI-2 to ISP and ISP to VIN, successful format propagation across pads, and clean stream-on/stream-off without reset or runtime PM errors.
