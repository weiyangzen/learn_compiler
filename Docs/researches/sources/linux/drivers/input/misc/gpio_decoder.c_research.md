# Research: sources/linux/drivers/input/misc/gpio_decoder.c

## Purpose
`gpio_decoder.c` reads an array of GPIO input lines as a binary-encoded value and reports changes as an absolute input axis. It is useful for simple hardware selectors or position encoders that expose parallel GPIO bits.

## Important APIs/Data Structures
`struct gpio_decoder` stores the GPIO descriptor array, device pointer, selected absolute axis, and last stable value. `gpio_decoder_get_gpios_state()` uses `gpiod_get_array_value_cansleep()` into a bitmap and `bitmap_read()` to convert up to 31 GPIOs into an integer.

The input device is configured with `input_set_abs_params()`, and polling is set up through `input_setup_polling()`.

## Control Flow
Probe reads optional `linux,axis`, acquires an unnamed GPIO array as inputs, validates there are at least two and at most 31 lines, reads optional `decoder-max-value`, allocates input, sets absolute axis parameters, installs the polling callback, and registers input.

On each poll, `gpio_decoder_poll_gpios()` reads the current encoded state. If the read succeeds and differs from `last_stable`, it reports the absolute value, syncs, and updates `last_stable`.

## Dependencies
The file depends on platform devices, GPIO consumer arrays, bitmap helpers, device properties, input polling, and OF matching.

## Integration Points
OF compatible is `gpio-decoder`; platform driver name is `gpio-decoder`. Firmware must describe a GPIO array and may provide `linux,axis` and `decoder-max-value`.

## Risks
There is no debounce or gray-code handling; the poll can observe transient intermediate states when several GPIO lines change near-simultaneously. `last_stable` starts at zero, so an initial hardware value of zero is not reported until it changes. Axis defaults to zero if `linux,axis` is absent, which corresponds to `ABS_X` but is implicit.

## Test/Build Signals
Build requires GPIO, input polling, and platform/OF support. Runtime validation should check that changing the GPIO bit pattern produces EV_ABS events on the configured axis, with max bounded by `decoder-max-value` or `2^ngpio - 1`.
