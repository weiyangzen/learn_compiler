# Research: sources/linux/drivers/input/joystick/adc-joystick.c

## Purpose
This driver exposes one or more ADC channels as a Linux input joystick. It supports both polled reads through `iio_read_channel_raw()` and interrupt/callback style buffered IIO sampling, selected by the optional `poll-interval` firmware property.

## Important APIs/data structures
`struct adc_joystick` owns the input device, IIO channels, optional callback buffer, channel count, and flexible array of `struct adc_joystick_axis`. `struct adc_joystick_axis` stores the Linux ABS code and whether the configured range was inverted. The key APIs are `devm_iio_channel_get_all()`, `iio_channel_get_all_cb()`, `input_setup_polling()`, `input_set_abs_params()`, and `module_platform_driver()`.

## Control flow
`adc_joystick_probe()` gets all IIO channels, reads `poll-interval`, validates channel count/storage size, allocates the device state and input device, and parses child firmware nodes in `adc_joystick_set_axes()`. In polling mode, `adc_joystick_poll()` reads every channel and reports ABS events. In callback mode, `adc_joystick_open()` starts the IIO callback buffer and `adc_joystick_handle()` decodes scan samples by storage width, endian, shift, sign, and scan index before reporting events.

## Dependencies
The file depends on the platform bus, firmware properties/OF compatible `"adc-joystick"`, the IIO consumer and callback-buffer interfaces, and the input core. Callback mode assumes IIO scan metadata is valid and all channels have the same storage width no larger than 16 bits.

## Integration points
Device tree or other firmware supplies child axis nodes with `reg`, `linux,code`, `abs-range`, and optional `abs-fuzz`/`abs-flat`. The input layer sees a `BUS_HOST` joystick named after the platform device. Runtime start/stop is tied to input open/close only in callback mode; polled mode is managed by input polling.

## Risks
Axis inversion uses `adc_joystick_invert(input, i, val)` with the loop index as the ABS axis argument, while reporting uses `axes[i].code`; if `linux,code` is not equal to the channel index, inversion may consult the wrong ABS min/max. Callback parsing rejects storage sizes other than 1 or 2 bytes and silently returns on malformed data. Polling mode skips storage-size validation, so platform descriptions must still ensure raw values match configured ranges.

## Test/build signals
Build coverage comes from enabling the ADC joystick platform driver and IIO/input dependencies. Useful runtime signals are successful probe without channel/child-count errors, visible ABS axes in evtest, correct inversion for nonsequential ABS codes, and successful IIO callback start/stop when no `poll-interval` is present.
