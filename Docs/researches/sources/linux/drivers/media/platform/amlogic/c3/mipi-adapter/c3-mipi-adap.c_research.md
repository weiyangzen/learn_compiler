# Research: sources/linux/drivers/media/platform/amlogic/c3/mipi-adapter/c3-mipi-adap.c

## Purpose

This file implements the Amlogic C3 MIPI adapter V4L2 bridge subdevice. The adapter receives raw CSI-2 data from an upstream receiver, configures frontend, direct DDR_RD0, PIXEL0, and alignment blocks, and outputs a normalized raw stream toward the ISP pipeline.

## Important APIs/Data Structures

- `struct c3_adap_device` contains three MMIO regions (`top`, `fd`, `rd`), clocks, subdev, two pads, async notifier, upstream source pad, and version info.
- Encoded register macros use `ADAP_REG_T()`, `ADAP_REG_F()`, and `ADAP_REG_R()` to select top, frontend, or reader submodules from a single register token.
- `struct c3_adap_pix_format` maps Bayer 10-bit and 12-bit media bus codes to MIPI CSI-2 data type values.
- `c3_mipi_adap_update_bits()` performs submodule-aware read-modify-write register updates.
- `c3_mipi_adap_subdev_init()` registers the subdevice named `c3-mipi-adapter` with sink/source pads and bridge entity function.

## Control Flow

- Probe allocates the device, reads OF match data, maps `top`, `fd`, and `rd` resources, obtains clocks, enables runtime PM, initializes the subdev, and registers async notifier/subdev state.
- Async registration parses endpoint 0 and creates immutable media links from the upstream bound subdev to the adapter sink.
- Stream enable finds the unique remote sink source pad, resumes runtime PM, reads the sink format, configures top reset/bypass, frontend window/VC/packet reception, direct reader mode, PIXEL0 data type, and alignment timing, then enables the upstream stream.
- Stream disable forwards disable to the upstream subdev, clears the cached source pad, and runtime-suspends the adapter.
- Format setting validates raw Bayer formats on the sink pad, clamps dimensions, sets RAW colorspace attributes, and mirrors the format to the source pad.

## Dependencies

- Uses V4L2 subdev, media controller, async notifier, fwnode graph, and link-validation APIs.
- Uses MIPI CSI-2 data type constants from `<media/mipi-csi2.h>`.
- Requires platform resources named `top`, `fd`, and `rd`, plus clocks named by `c3_mipi_adap_info`: `vapb` and `isp0`.
- Depends on firmware graph endpoints to bind the upstream source.

## Integration Points

- Device tree compatible string is `amlogic,c3-mipi-adapter`.
- It is intended to sit between the C3 MIPI CSI-2 receiver and the C3 ISP core, passing RAW10/RAW12 Bayer media bus formats through unchanged.
- Runtime PM integrates with stream on/off so clocks are prepared only while the subdevice is active.
- Source pad output format mirrors sink format, making downstream ISP format negotiation depend on upstream sensor/CSI format.

## Risks

- `c3_mipi_adap_cfg_pixel0()` dereferences the format lookup result; state validation must prevent unsupported codes from reaching stream start.
- The code assumes virtual channel 0, RAW packet reception, and direct path operation; multi-VC or YUV use would require new programming paths.
- `pm_runtime_resume_and_get()` return value is not checked, so clock-enable failures during stream start may not stop register access.
- Missing endpoint 0 returns `-ENOTCONN`, causing probe failure even if the hardware resources exist.

## Test/Build Signals

- Build signal: enabling `CONFIG_VIDEO_C3_MIPI_ADAPTER` should compile the subdev driver with V4L2 fwnode and subdev APIs.
- Probe signal: logs should show no ioremap or clock failures for `top`, `fd`, `rd`, `vapb`, and `isp0`.
- Media graph signal: the subdevice should expose one sink and one source pad with an immutable upstream link.
- Runtime signal: streaming a supported RAW10/RAW12 Bayer format should enable upstream streaming and program frontend, PIXEL0, and alignment registers without format conversion.
