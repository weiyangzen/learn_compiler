# Research: sources/linux/drivers/media/i2c/st-mipid02.c

## Purpose

`st-mipid02.c` is a V4L2 media-controller I2C subdevice driver for the ST MIPID02 CSI-2 to parallel bridge. It receives MIPI CSI-2 on a firmware-described sink endpoint, converts selected serial media-bus formats to a parallel output format, configures lane polarity/swap/timing registers, binds asynchronously to the upstream sensor, and manages runtime power for clock, regulators, and reset GPIO.

## Important APIs/Data Structures

- `struct mipid02_dev` stores the I2C client, regulators, V4L2 subdevice, CCI regmap, three media pads, xclk, reset GPIO, parsed RX/TX endpoints, async notifier, bound source subdevice/pad, and cached register values.
- `mipid02_supported_fmt_codes[]` lists supported RAW8/10/12 Bayer, YUV422, RGB565, BGR888, greyscale, and JPEG bus formats.
- `bpp_from_code()`, `data_type_from_code()`, `get_fmt_code()`, and `serial_to_parallel_code()` map V4L2 media-bus codes to bits-per-pixel, CSI-2 data types, supported fallback codes, and parallel output codes.
- `mipid02_configure_from_rx()`, `_tx()`, and `_code()` build the register image for lane configuration, parallel output flags, data type selection, and pixel width.
- `.enable_streams` and `.disable_streams` implement power, register programming, upstream stream forwarding, and lane shutdown.
- Async notifier callbacks create an immutable media link from the upstream sensor source pad to sink pad 0.

## Control Flow

Probe allocates the bridge, initializes the I2C subdevice, gets `xclk`, validates the clock rate is 6 to 27 MHz, gets optional reset GPIO and required `VDDE`/`VDDIN` regulators, creates the CCI regmap, initializes three media pads, finalizes subdevice state, powers the chip on, performs a register-read detection probe, parses the parallel TX endpoint on port 2, parses the CSI-2 RX endpoint on port 0, registers an async notifier for the remote source, enables runtime PM autosuspend, and registers the subdevice.

Format state starts at 640x480 SBGGR8. Sink 0 can be set to any supported serial format. Source format mirrors sink 0 with serial formats converted to parallel bus codes where needed. Sink 1 is present as a pad but not supported by format setting or streaming.

Stream enable requires a bound upstream subdevice. It clears cached registers, gets the active sink-0 format, validates the CSI-2 clock lane is lane 0, configures data lane enables/polarities and optional lane swap, obtains upstream link frequency through `v4l2_get_link_freq()`, configures parallel bus width and sync/pixel-clock polarities, writes all CCI registers, then enables streams on the upstream source pad. Stream disable disables upstream streams first, clears lane enable registers, and releases runtime PM.

Remove unregisters and cleans the notifier/subdevice, disables runtime PM, powers off if needed, and cleans media entity resources.

## Dependencies

- Linux clock, GPIO, regulator, runtime PM, OF graph, I2C, and delay APIs.
- V4L2 fwnode endpoint parsing, async notifier, media entity, subdevice state, stream helpers, and link validation.
- V4L2 CCI regmap helpers and MIPI CSI-2 data type constants.
- Firmware graph with port 0 as CSI-2 RX and port 2 as parallel TX.

## Integration Points

- Device tree compatible is `st,st-mipid02`; I2C driver name is `st-mipid02`.
- Exposes a bridge media entity `MEDIA_ENT_F_VID_IF_BRIDGE` with two sink pads and one source pad, though sink 1 is not implemented.
- Creates an immutable enabled media link from the remote sensor to sink pad 0 when the async notifier binds.
- Downstream parallel receivers consume the source pad format and parallel bus flags parsed from firmware.
- Upstream sensors must expose link frequency controls or compatible link-frequency data for `v4l2_get_link_freq()`.

## Risks

- Sink pad 1 is declared but unsupported, so graph users may see a pad that cannot be configured.
- Stream enable fails if upstream link frequency is unavailable, even if other timing data exists.
- Lane mapping support is narrow: clock lane must be 0, maximum two data lanes, and data lane swap is inferred from data lane 0 being lane 2.
- Error cleanup in stream enable clears only lane registers and relies on runtime PM cleanup; partial configuration of non-lane registers may remain until next power cycle or stream enable.
- `mipid02_parse_tx_ep()` logs "port1" while looking for port 2, which can confuse diagnostics.

## Test/Build Signals

- Build should cover OF graph, V4L2 async, CCI, runtime PM, regulators, clocks, and media-controller subdevice state.
- Probe tests should validate clock frequency limits, regulator/reset acquisition, detection read, TX/RX endpoint parsing, data-lane count rejection, notifier registration, and cleanup paths.
- Format tests should enumerate all supported sink codes, source serial-to-parallel conversion, fallback to the first supported code, and sink 1 rejection.
- Streaming tests should cover lane polarity/swap combinations, one-lane and two-lane configurations, parallel sync/PCLK flags, JPEG data-selection behavior, upstream stream enable/disable ordering, and link-frequency failure.
