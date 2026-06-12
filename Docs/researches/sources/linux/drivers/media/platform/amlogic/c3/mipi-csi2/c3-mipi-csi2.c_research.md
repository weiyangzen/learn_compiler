# Research: sources/linux/drivers/media/platform/amlogic/c3/mipi-csi2/c3-mipi-csi2.c

## Purpose

This file implements the Amlogic C3 MIPI CSI-2 receiver V4L2 bridge subdevice. It configures APHY, DPHY, and CSI-2 host registers based on firmware-described lane topology and upstream link frequency, then forwards the raw Bayer stream from an image sensor toward the C3 MIPI adapter.

## Important APIs/Data Structures

- `struct c3_csi_device` contains APHY/DPHY/HOST MMIO bases, clocks, subdev, pads, async notifier, upstream source pad, parsed MIPI CSI-2 bus configuration, and version info.
- Register tokens are encoded with `CSI2_REG_A()`, `CSI2_REG_D()`, and `CSI2_REG_H()` so `c3_mipi_csi_write()` can route writes to the correct submodule.
- `c3_mipi_csi_formats[]` lists supported RAW10 and RAW12 Bayer media bus formats.
- `c3_mipi_csi_start_stream()` reads upstream link frequency, derives lane rate, validates the 1.5 Gbps limit, and programs APHY, DPHY, and HOST blocks.
- `c3_mipi_csi_async_register()` parses the fwnode endpoint and stores `vep.bus.mipi_csi2` lane data.

## Control Flow

- Probe allocates state, obtains OF match data, maps named `aphy`, `dphy`, and `host` resources, gets clocks, enables runtime PM, initializes the subdev, and registers async notifier/subdev.
- Async binding creates immutable links from the sensor or upstream transmitter to the CSI-2 sink pad and stores parsed MIPI CSI-2 endpoint data.
- Format setting accepts supported raw Bayer formats on the sink pad, clamps dimensions, applies RAW colorspace metadata, and mirrors the result to the source pad.
- Stream enable resolves the unique remote source pad, resumes runtime PM, starts the CSI hardware, and then enables upstream streaming.
- Stream disable forwards stream disable upstream, clears the cached pad, and drops the runtime-PM reference.

## Dependencies

- Uses V4L2 async, fwnode endpoint parsing, subdev, and media-controller APIs.
- Uses `v4l2_get_link_freq()` to obtain link frequency from the upstream pad.
- Requires platform resources named `aphy`, `dphy`, and `host`, plus clocks named `vapb` and `phy0`.
- Depends on the device tree endpoint using `V4L2_MBUS_CSI2_DPHY` compatible data.

## Integration Points

- Device tree compatible string is `amlogic,c3-mipi-csi2`.
- Upstream integration is with an image sensor or transmitter that exposes link-frequency controls and a media pad.
- Downstream integration is via the source pad, typically linked to `c3-mipi-adapter`.
- Runtime PM gates clock preparation around active streams.

## Risks

- `c3_mipi_csi_enable_streams()` calls `c3_mipi_csi_start_stream()` but ignores its return value, so link-frequency or lane-rate failures may not prevent upstream stream enable.
- `pm_runtime_resume_and_get()` return value is not checked before register writes.
- DPHY code enables all four data lanes at the PHY control level while host lane count is set from parsed bus data; lane masking assumptions should be verified against hardware.
- Timing values are mostly fixed except settle calculation, so unusual sensors or board routing may need additional tuning.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_C3_MIPI_CSI2` should compile with current V4L2 fwnode/subdev APIs and math helpers.
- Probe signal: named MMIO resources, clocks, and endpoint parsing must succeed.
- Media graph signal: the subdevice should expose a sink/source bridge with an immutable upstream sensor link.
- Runtime signal: streaming should obtain a valid link frequency, stay at or below 1.5 Gbps lane rate, program APHY/DPHY/HOST registers, and pass raw Bayer frames downstream.
