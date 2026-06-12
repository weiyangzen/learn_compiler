# Research: sources/linux/drivers/media/platform/xilinx/xilinx-csi2rxss.c

## Purpose
This driver exposes the Xilinx MIPI CSI-2 Rx Subsystem as a V4L2 subdevice. It receives CSI-2 data from an upstream transmitter/sensor, converts it to AXI4-Stream, handles interrupts and event counters, and provides pad format negotiation for the media graph.

## Important APIs/data structures
`struct xcsi2rxss_state` stores the subdevice, active/default format, event counters, remote subdevice, reset GPIO, clocks, MMIO base, maximum lanes, configured datatype, pads, lock, streaming state, dynamic-lane flag, and VCX flag. Key helpers include register accessors, CSI datatype/media-bus lookup functions, soft/hard reset, event logging, `xcsi2rxss_start_stream`, `xcsi2rxss_stop_stream`, IRQ handler, pad format callbacks, OF parser, probe, and remove.

## Control flow
Probe allocates state, duplicates two clock descriptors, gets optional reset GPIO, parses DT properties/endpoints, maps registers, requests the IRQ, enables clocks, initializes mutex/state, resets hardware, sets up sink/source pads, default format, subdevice ops, and async registration. Stream-on resets counters, enables the core, soft-resets it, enables interrupts, caches the remote sink subdevice, and starts upstream streaming. Stream-off stops upstream streaming, disables interrupts/core, clears streaming, and performs a hard reset. The IRQ handler acknowledges status, drains short-packet FIFO, disables the core on stream-line-buffer-full, and increments normal/VCX event counters.

## Dependencies
The driver depends on platform OF, fwnode CSI-2 endpoint parsing, MIPI CSI-2 datatype constants, GPIO, IRQ, clock bulk APIs, V4L2 subdev/media APIs, and the shared Xilinx VIP pad constants. DT must provide `xlnx,csi-pxl-format`, `xlnx,vfb`, sink/source endpoints, and optionally CSI v2/VCX/active-lane properties.

## Integration points
It participates in the Xilinx media graph as a two-pad subdevice, normally between a CSI-2 source and downstream video IP or DMA. The composite VIPP driver discovers it through async graph parsing. Upstream streaming is controlled through the remote subdevice’s `video.s_stream`.

## Risks
Only operation with `xlnx,vfb` is supported. Some datatypes require `xlnx,en-csi-v2-0`; unsupported DT data types fail probe. `xcsi2rxss_start_stream()` assumes the remote subdevice exists before calling `s_stream`. Stream-line-buffer-full disables the core but only leaves a TODO for pipeline notification. Format setting only updates the sink format and enforces datatype compatibility, so userspace must align the rest of the graph.

## Test/build signals
Build requires `CONFIG_VIDEO_XILINX_CSI2RXSS` and its base Xilinx media dependencies. Runtime signals include successful clock/IRQ setup, two-pad subdevice registration, valid media bus code enumeration for RAW8 and configured datatype, event counters visible through log-status, and stream-on/off correctly controlling interrupts and upstream streaming.
