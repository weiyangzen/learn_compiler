# Research: sources/linux/drivers/media/i2c/og0ve1b.c

## Purpose

This file implements a V4L2 sub-device driver for the OmniVision OG0VE1B image sensor. It exposes one 640x480 120 fps monochrome/raw mode over CSI-2, handles sensor power sequencing, validates firmware endpoint link frequencies, programs the mode table through V4L2 CCI helpers, and registers the sensor as an async media entity.

## Important APIs/Data Structures

- `struct og0ve1b` is the driver state: device, CCI regmap, XVCLK, reset GPIO, three regulators, V4L2 subdev/media pad, control handler, cached `pre_isp` test-pattern register, and exposure/vblank controls.
- `struct og0ve1b_mode` describes mode geometry and timing (`width`, `height`, `hts`, `vts`, `bpp`) plus a `cci_reg_sequence` list. Only `supported_modes[0]` exists.
- V4L2 controls include read-only `LINK_FREQ`, `PIXEL_RATE`, read-only `HBLANK`, mutable `VBLANK`, `ANALOGUE_GAIN`, `EXPOSURE`, test pattern, and firmware node properties.
- Register access uses `devm_cci_regmap_init_i2c()`, `cci_read()`, `cci_write()`, and `cci_multi_reg_write()` with 16-bit register addresses.
- Streaming is wired through modern pad stream ops (`enable_streams`/`disable_streams`) plus `v4l2_subdev_s_stream_helper`.

## Control Flow

Probe allocates state, initializes the I2C subdev, creates a CCI regmap, checks a 24 MHz XVCLK, parses the CSI-2 endpoint link-frequency list, acquires reset/regulators, powers the sensor, validates `OG0VE1B_CHIP_ID`, reads the initial `PRE_ISP` value, creates controls, initializes the media entity and subdev state, enables runtime PM, registers the async sensor subdev, and idles the device.

On stream enable, the driver resumes runtime PM, issues a software reset, writes the fixed 640x480 mode sequence, applies pending V4L2 controls, and writes `OG0VE1B_MODE_STREAMING`. On stream disable it writes standby and releases runtime PM with autosuspend.

Control updates first adjust exposure range when `VBLANK` changes. If the device is active, controls write analog gain, exposure (`val << 4`), VTS, or the test-pattern bit while preserving cached `pre_isp` bits.

## Dependencies

The driver depends on Linux V4L2 subdev/media-entity infrastructure, V4L2 CCI/regmap helpers, fwnode endpoint parsing, runtime PM, regulator bulk APIs, GPIO descriptors, and sensor clock helpers. Firmware must provide a CSI-2 endpoint with the supported 500 MHz link frequency and compatible string `ovti,og0ve1b`.

## Integration Points

- Device tree match: `ovti,og0ve1b`.
- Supplies: `avdd`, `dovdd`, `dvdd`; optional `reset` GPIO; XVCLK expected at 24 MHz.
- Media bus format is fixed to `MEDIA_BUS_FMT_Y8_1X8`.
- Registers as `MEDIA_ENT_F_CAM_SENSOR` with one source pad and V4L2 async sensor registration.

## Risks

- The driver exposes only one mode and hard-codes control calculations against `supported_modes[0]`; adding modes requires auditing every control path.
- `og0ve1b_enum_frame_size()` contains a duplicated `if (fse->index >= ARRAY_SIZE(supported_modes))` line. It is logically redundant and indicates possible source corruption.
- `pixel_rate` is computed as `link_freq / bpp`, unlike the common CSI-2 formula including DDR and lane count. This may underreport pixel rate unless the link-frequency definition is intentionally pre-scaled.
- Test-pattern control relies on the cached power-on `pre_isp` value, so later external changes to that register are not reflected.

## Test/Build Signals

- Compile coverage should include this file with `CONFIG_VIDEO_OG0VE1B` or the relevant media I2C driver selection to catch syntax and V4L2 API drift.
- Runtime smoke tests should verify probe, chip ID read `0xc75645`, async subdev registration, media graph link validation, `VIDIOC_SUBDEV_ENUM_*`, stream on/off, and controls for exposure, gain, vblank, and test pattern.
- Endpoint validation should be tested with missing endpoint, unsupported link frequency, and non-24 MHz XVCLK cases.
