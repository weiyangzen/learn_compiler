# Research: sources/linux/drivers/media/platform/cadence/cdns-csi2rx.c

## Purpose
This file implements the Cadence MIPI CSI-2 RX controller as a V4L2 subdevice bridge. It receives CSI-2 from one sink pad, exposes up to four source stream pads, manages clocks/resets/DPHY setup, and forwards streaming to the remote source subdevice.

## Important APIs/data structures
`struct csi2rx_priv` stores device resources, clocks, resets, D-PHY, lane mapping, hardware limits, per-stream pixels-per-clock configuration, error counters, subdevice, notifier, pads, and remote source information. `struct csi2rx_fmt` describes supported media bus codes with bus bits-per-pixel and maximum pixels per clock. `struct csi2rx_event` maps error IRQ bits to log names.

The main V4L2 APIs are pad ops for enum/get/set format, video `s_stream`, core `log_status`, async notifier binding, and media entity link validation/get-fwnode-pad operations. The exported `cdns_csi2rx_negotiate_ppc()` lets a downstream module negotiate pixels per clock per source pad.

## Control flow
Probe allocates state, reads resources and hardware capability registers, parses the CSI-2 endpoint and lane map, sets up an async notifier for the remote source, initializes a five-pad media entity, optionally requests an error IRQ, finalizes subdev state, and registers the async subdevice. When the remote source binds, the driver records its source pad and creates an immutable enabled link to the RX sink.

On stream enable, a mutex-protected reference count starts hardware only for the first user. `csi2rx_start()` enables the register clock, resets the block, configures error IRQ masks, programs static lane mapping, enables D-PHY lanes and optional external PHY configuration, configures all stream outputs with FIFO and virtual-channel selection, enables stream clocks/resets, enables the system clock/reset, and starts the upstream subdevice. Stop reverses this path on the last user, stopping streams, polling for not-ready status, asserting resets, disabling clocks, stopping the upstream subdevice, and powering off the D-PHY.

## Dependencies
The driver depends on platform MMIO, clocks, resets, optional IRQs, OF graph parsing, generic PHY and MIPI D-PHY helpers, V4L2 fwnode/subdev/media APIs, and the public Cadence media header for the exported negotiation API.

## Integration points
Compatible strings are `starfive,jh7110-csi2rx` and `cdns,csi2rx`. The endpoint must be `V4L2_MBUS_CSI2_DPHY`, with data lane information. It links to an upstream source subdevice and exposes source pads to downstream consumers. Error counters are visible through subdev log-status.

## Risks
Internal D-PHY support is explicitly unsupported when no external PHY is supplied. Lane mapping is sensitive because unused lanes must still be uniquely mapped. Streaming currently enables all hardware streams and maps only virtual channel 0, limiting dynamic multi-VC behavior. Reference counting must remain balanced; disabling with count underflow would corrupt hardware state. Optional error IRQ absence reduces diagnostics.

## Test/build signals
Build requires `CONFIG_VIDEO_CADENCE_CSI2RX` and selected PHY/V4L2 dependencies. Runtime signals include probe info showing lane/stream counts and D-PHY type, async link creation, successful media graph validation, successful `s_stream`, no stream stop poll warnings, and log-status error counters remaining stable during clean capture.
