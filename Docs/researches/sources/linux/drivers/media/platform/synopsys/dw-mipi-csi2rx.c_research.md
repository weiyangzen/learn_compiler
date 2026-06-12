# Research: sources/linux/drivers/media/platform/synopsys/dw-mipi-csi2rx.c

## Purpose
This file implements a V4L2 subdevice driver for the Synopsys DesignWare MIPI CSI-2 receiver. It exposes the receiver as a media bridge with one sink pad and one source pad, configures the CSI-2 PHY, maps SoC-specific register layouts, and forwards stream enable and disable operations between an upstream camera sensor/subdevice and a downstream receiver.

## Important APIs/Data Structures
The core state is `struct dw_mipi_csi2rx_device`, which holds MMIO base, clock bulk data, PHY and reset handles, V4L2/media pads, async notifier, parsed bus type, lane count, supported formats, and `struct dw_mipi_csi2rx_drvdata`. The drvdata describes register maps and optional SoC hooks for D-PHY reset and IPI enablement.

`struct dw_mipi_csi2rx_format` maps V4L2 media bus codes to bit depth and CSI-2 data type. The static `formats[]` table covers YUV422, RGB888, and RAW8/10/12 Bayer bus formats. The driver registers `v4l2_subdev_pad_ops` for format enumeration, format propagation, routing, frame descriptors, and stream control.

Register access is abstracted through `dw_mipi_csi2rx_has_reg()`, `dw_mipi_csi2rx_get_regaddr()`, `dw_mipi_csi2rx_read()`, and `dw_mipi_csi2rx_write()`, allowing rk3568 and imx93 variants to share code despite different register offsets and optional registers.

## Control Flow
Probe allocates device state, maps MMIO, retrieves match data, clocks, PHY, and optional reset, enables runtime PM, initializes the PHY, and registers the subdevice. Registration parses endpoint 0 from firmware, validates CSI-2 D-PHY or C-PHY bus type, stores lane count, registers an async notifier for the remote endpoint, initializes pads, finalizes subdevice state, and registers the async subdevice.

Streaming starts through `dw_mipi_csi2rx_enable_streams()`: the driver translates source streams to sink streams, resumes runtime PM, calls `dw_mipi_csi2rx_start()`, then enables the upstream remote subdevice stream. Start validates 1-4 lanes, reads link frequency from the remote source pad, configures the PHY for D-PHY mode, resets the receiver, writes lane count and control registers, powers on the PHY, deasserts resets, and optionally enables IPI for imx93. Stop powers off the PHY, resets the controller, masks interrupts where present, disables the remote stream, and drops runtime PM.

Format setting only allows sink pad changes; the selected sink format is copied to the opposite source stream. Routing is restricted to one-to-one routes and initialized with a single active sink-to-source route and the default RAW10 3840x2160 format.

## Dependencies
This driver depends on Linux platform device probing, firmware graph endpoints, V4L2 subdev/media controller APIs, async notifiers, the generic PHY MIPI D-PHY helpers, runtime PM, reset controls, and bulk clocks. It uses MIPI CSI-2 datatype constants from media headers and SoC match data for `fsl,imx93-mipi-csi2` and `rockchip,rk3568-mipi-csi2`.

## Integration Points
The sink pad links to the remote sensor or CSI-2 transmitter discovered from firmware. The source pad links to the downstream capture pipeline. Frame descriptors are forwarded from the remote source, so virtual channel/data type metadata remains owned by the upstream subdevice. Runtime PM controls clocks and resets around active streaming.

## Risks
The C-PHY path is explicitly unimplemented and returns `-EOPNOTSUPP`. The imx93 IPI enable path uses `csi2->formats->csi_dt`, which selects the first supported format rather than the active pad format; this may program the wrong CSI-2 data type for non-default formats. The file also contains duplicated statements and malformed-looking duplicated initializer text in the sampled source, which is a strong build-risk signal. Stream enable assumes a connected remote pad and does not explicitly guard a missing `media_pad_remote_pad_first()` result before dereferencing.

## Test/Build Signals
Useful build signals are module compilation for both supported compatibles and `COMPILE_TEST`, with attention to syntax around the duplicated snippets. Runtime validation should cover `media-ctl` link setup, `v4l2-ctl` format propagation, D-PHY link-frequency negotiation, one-to-one route setup, and stream on/off with runtime PM transitions. Hardware testing should include imx93 RAW/YUV/RGB formats to confirm IPI datatype programming.
