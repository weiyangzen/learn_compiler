# Research: sources/linux/drivers/media/platform/nxp/imx-mipi-csis.c

## Purpose

This file implements the NXP i.MX MIPI CSI-2 CSIS receiver as a V4L2 sub-device and media-entity bridge. It configures Samsung CSIS IP versions found on i.MX7/i.MX8 SoCs, negotiates media-bus formats, connects to an upstream sensor subdev, manages D-PHY/clocks/runtime PM, handles interrupts, and reports frame/error counters.

## Important APIs/Data Structures

- Register macros define CSIS common control, clock control, interrupt status/masks, D-PHY controls, ISP channel format/resolution, frame counters, and debug interrupt fields.
- `struct mipi_csis_event` and `mipi_csis_events[]` map interrupt bits to named counters.
- `struct mipi_csis_info` describes SoC IP version and clock count.
- `struct mipi_csis_device` stores resources, subdev/media pads, async notifier, upstream source, CSI-2 bus config, lane/timing values, event counters, and debugfs overrides.
- `struct csis_pix_format` and `mipi_csis_formats[]` map media-bus codes to CSI-2 data types and output bus codes.
- `mipi_csis_subdev_ops`, `mipi_csis_entity_ops`, and notifier ops are the V4L2/media callback surfaces.

## Control Flow

Probe allocates device state, copies event definitions, parses DT channel count and endpoint data, maps registers, gets IRQ/PHY/clocks, resets PHY, requests IRQ, initializes the subdev pads/entity, registers async notifier links, creates debugfs, and enables runtime PM.

Format negotiation occurs on the sink pad; the source pad mirrors the sink except for output code adjustments. Streaming enable locks active state, discovers active data lanes, calculates lane rate and settle timings from the upstream link frequency, resumes runtime PM, programs lane count, format, resolution, D-PHY timing, clocks, and interrupts, then enables upstream streaming. Disable reverses the upstream stream, stops CSIS, logs counters, and drops runtime PM.

The IRQ handler reads normal and debug interrupt sources, acknowledges them, updates counters under spinlock, and queues frame-sync events on frame start.

## Dependencies

The driver depends on V4L2 subdev/media-controller APIs, V4L2 fwnode endpoint parsing, async notifier support, MIPI CSI-2 helpers, clocks, reset, regulator/PHY support, runtime PM, debugfs, and device-tree graph endpoints.

## Integration Points

It binds `fsl,imx7-mipi-csi2` and `fsl,imx8mm-mipi-csi2`. Media graph links connect the sink pad to a sensor and the source pad to a downstream CSI/ISI receiver. Debugfs exposes `debug_enable`, `dump_regs`, `tclk_settle`, and `ths_settle`.

## Risks

Lane reordering is rejected; DT endpoints must use sequential lanes. Settle timing depends on upstream link-frequency reporting and debug overrides can mask timing bugs. JPEG bus code is mapped to RAW8 for practical downstream compatibility, which is a deliberate protocol compromise. Interrupt counters are best-effort diagnostics and must be protected by the spinlock.

## Test/Build Signals

Build signals include `CONFIG_VIDEO_IMX_MIPI_CSIS` compiling with subdev and fwnode support. Runtime signals include async notifier binding to the upstream sensor, valid media links, successful `s_stream`, frame-sync events, non-increasing error counters in `log_status`, readable debugfs register dumps, and no `Unable to obtain link frequency` or lane-rate errors.
