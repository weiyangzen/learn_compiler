# Research: sources/linux/drivers/input/touchscreen/resistive-adc-touch.c

## Purpose
`resistive-adc-touch.c` is a generic resistive touchscreen input driver for boards that expose touch channels through the IIO consumer API. It converts sampled X/Y and optional pressure or Z1/Z2 channels into single-touch input events.

## Important APIs/Data Structures
`struct grts_state` stores plate resistance, minimum pressure, pressure availability, IIO channel list, IIO callback buffer, input device, touchscreen properties, and channel index mapping. `enum grts_ch_type` names the logical channels: X, Y, pressure, Z1, and Z2. The driver uses `devm_iio_channel_get_all()`, `iio_channel_get_all_cb()`, `iio_channel_start_all_cb()`, `iio_channel_stop_all_cb()`, `device_property_match_string()`, and `touchscreen_report_pos()`.

## Control Flow
`grts_probe()` gets all IIO channels, requires `io-channel-names`, maps X/Y and optional pressure or Z1/Z2 channels, reads optional `touchscreen-min-pressure`, allocates an input device, configures ABS_X/ABS_Y and optional ABS_PRESSURE, parses touchscreen properties, registers input, creates the IIO callback buffer, and installs a managed release action. `grts_open()` starts the IIO callback buffer, and `grts_close()` stops it. `grts_cb()` receives a scan sample, extracts X/Y, computes pressure directly or from Z1/Z2 and X-plate resistance, reports BTN_TOUCH release when coordinates are zero or pressure is below threshold, otherwise reports position, pressure, and touch-down state.

## Dependencies
This driver depends on platform device registration, device properties or OF, the IIO consumer callback-buffer interface, and the input touchscreen helper. Z1/Z2 pressure calculation requires the `touchscreen-x-plate-ohms` property.

## Integration Points
The platform driver is named `resistive-adc-touch` and matches the OF compatible of the same name. Board integration is mostly in device tree: `io-channel-names` defines channel order, optional `touchscreen-min-pressure` tunes release filtering, and standard touchscreen properties can invert/swap/size axes.

## Risks
Channel order errors produce swapped or invalid data because the callback buffer is indexed by names resolved at probe. Z1 without valid Z2 or missing `touchscreen-x-plate-ohms` breaks pressure setup. The release heuristic treats X=0 and Y=0 as no touch, so panels that legitimately report origin touches may lose events. Pressure math avoids division only when X and Z1 are nonzero; otherwise pressure falls to zero.

## Test/Build Signals
Build requires IIO consumer support and the generic ADC resistive touch driver. Runtime tests should verify IIO channel acquisition, open/close starting and stopping the buffer, touch down/up around the pressure threshold, coordinate transforms from touchscreen properties, and the Z1/Z2 pressure path on hardware that does not expose a direct pressure channel.
