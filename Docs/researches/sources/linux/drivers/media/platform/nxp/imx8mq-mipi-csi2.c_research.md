# Research: sources/linux/drivers/media/platform/nxp/imx8mq-mipi-csi2.c

## Purpose

This file implements the NXP i.MX8MQ/i.MX8QXP/i.MX8ULP MIPI CSI-2 receiver as a V4L2 subdevice. It parses the CSI-2 endpoint, bridges a remote sensor subdev to a downstream media link, configures CSI-2 receiver registers and SoC-specific GPR/CSR PHY controls, and manages runtime/system power.

## Important APIs/Data Structures

- `struct csi_state` owns device resources, register base, clocks, reset, subdev/pads, async notifier, remote source subdev, CSI-2 bus config, state bits, GPR/CSR regmap, and interconnect path.
- `struct imx8mq_plat_data` supplies SoC-specific PHY enable/disable callbacks and whether the variant uses an MMIO CSR regmap.
- `struct csi2_pix_format` and `imx8mq_mipi_csi_formats[]` define pass-through media bus codes and bits per pixel.
- `imx8mq_mipi_csi_subdev_ops`, pad ops, video ops, internal ops, and entity ops expose the receiver as a two-pad media bridge.
- Power state is tracked with `ST_POWERED`, `ST_STREAMING`, and `ST_SUSPENDED`.

## Control Flow

- Probe allocates `csi_state`, parses reset and GPR/CSR resources, maps receiver registers, gets all clocks, locates the `esc` clock, initializes the subdev/pads, initializes optional interconnect bandwidth, enables runtime PM, and registers the async notifier plus subdev.
- Async registration parses endpoint 0 as CSI-2 D-PHY, rejects lane reordering, stores lane count/flags, adds the remote fwnode, and creates immutable fwnode links to the sink pad when the sensor binds.
- Format operations are pass-through: sink format must be one of the listed CSI-2 codes, source format mirrors the sink, and no transcoding is allowed.
- `imx8mq_mipi_csi_s_stream()` resumes PM on enable, rejects streaming while suspended, starts local hardware, starts the remote source subdev, and updates `ST_STREAMING`; disable reverses the source and receiver.
- Start streaming asserts/deasserts reset, programs lane count, disabled lanes, IRQ mask, VC-ignore mode, and FIFO send level, calculates HS settle from remote link frequency and `esc` clock, then calls the SoC-specific PHY enable path.
- Runtime/system suspend stops hardware, disables clocks, drops interconnect bandwidth, and marks suspend state; resume restores clocks and restarts hardware if it had been streaming.

## Dependencies

- Uses V4L2 subdev, fwnode endpoint parsing, media links, async notifier, runtime PM, reset controls, clocks, regmap/syscon, interconnect, and regulator/reset kernel APIs.
- Relies on the remote sensor subdev for link frequency via `v4l2_get_link_freq()`.
- SoC-specific enable paths use either a syscon GPR property (`fsl,mipi-phy-gpr`) or a second MMIO resource exposed as CSR.

## Integration Points

- The subdev has a sink pad connected to the sensor and a source pad connected to the rest of the media pipeline.
- Downstream users rely on source and sink formats being identical.
- Runtime PM controls clocks and interconnect bandwidth for receiver access.
- OF compatibles select `imx8mq_data` or `imx8qxp_data` behavior.

## Risks

- HS settle calculation depends on valid remote link frequency and a nonzero `esc` clock; missing sensor controls prevent streaming.
- Lane reordering is explicitly unsupported, so device tree endpoints must use lanes 1..N in order.
- Start-stream error handling starts local hardware before the remote source; failures after PHY enable must leave runtime PM balanced.
- The listed source includes empty format-table entries and a duplicated `v4l2_subdev_state_get_format()` assignment, which are visible review/build concerns.

## Test/Build Signals

- Build should compile the platform driver and OF match table with runtime PM and interconnect support.
- Device-tree validation should include both syscon-GPR and CSR-resource variants.
- Runtime tests should cover async sensor binding, media link creation, format propagation, `s_stream` enable/disable, missing link-frequency failure, invalid lane mapping, and system/runtime suspend during streaming.
