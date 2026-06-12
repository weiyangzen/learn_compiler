# Research: sources/linux/drivers/media/platform/cadence/cdns-csi2tx.c

## Purpose
This file implements the Cadence MIPI CSI-2 TX controller as a V4L2 subdevice bridge. It accepts up to four input stream pads, multiplexes them onto one CSI-2 source pad, configures data types and line formats, and supports CSI2TX D-PHY setup variants.

## Important APIs/data structures
`struct csi2tx_priv` stores device resources, clocks, pad formats, lane configuration, hardware limits, subdevice, pads, stream reference count, and variant operations. `struct csi2tx_fmt` maps media bus codes to CSI-2 data types and bytes per pixel. `struct csi2tx_vops` abstracts D-PHY setup for v1.3 and v2.1 register layouts.

The V4L2 API surface consists of pad operations for media bus code enumeration and per-sink-pad formats, plus video `s_stream`. The source pad has no single format because the CSI-2 link can multiplex streams.

## Control flow
Probe allocates state, maps registers, obtains `p_clk`, `esc_clk`, and per-stream pixel clocks, reads hardware capability registers, selects variant ops from OF match data, initializes the V4L2 subdev and media pads, parses lane configuration from endpoint 0, initializes default sink-pad formats, and registers the async subdevice.

On first stream enable, `csi2tx_start()` soft-resets the controller, enters configuration mode, runs variant D-PHY setup if available, iterates enabled links into sink stream pads, programs data type and line format registers for each active stream, sets stream FIFO fill level, and exits configuration mode. Additional users increment a reference count without reconfiguring. On final disable, `csi2tx_stop()` requests configuration mode plus software reset.

## Dependencies
The file depends on platform MMIO, clocks, OF graph parsing, V4L2 fwnode/subdev/media APIs, MIPI CSI-2 data type definitions, and kernel bitfield helpers. It uses internal D-PHY registers rather than the generic PHY API.

## Integration points
Compatible strings include `cdns,csi2tx`, `cdns,csi2tx-1.3`, and `cdns,csi2tx-2.1`. Device-tree endpoint data supplies CSI-2 lane count and lane numbers. Media-controller links determine which sink stream pads are active when hardware is configured.

## Risks
Only two media bus formats are supported: UYVY8_1X16 and RGB888_1X24. Source-pad format is not modeled due to multiplexing limitations. Stream-to-data-type mapping is static and noted as incomplete. FIFO fill level is a hard-coded TODO. Error cleanup in probe is minimal after media entity initialization and async registration. Stream reference counting must remain balanced.

## Test/build signals
Build requires `CONFIG_VIDEO_CADENCE_CSI2TX`. Runtime signals include probe info reporting lane and stream counts, valid endpoint lane parsing, media graph links into sink pads, successful stream enable/disable, and correct CSI-2 output observed by a downstream receiver.
