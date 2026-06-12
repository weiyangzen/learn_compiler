# Research: sources/linux/drivers/gpio/gpio-line-mux.c

## Purpose
This driver provides a virtual input-only gpiochip that multiplexes multiple logical GPIO lines onto one real GPIO plus a mux controller. Each logical line corresponds to one mux state.

## Important APIs/Data Structures
`struct gpio_lmux` stores the gpiochip, mux control, consumed muxed GPIO descriptor, number of mux states, and flexible array of state IDs. Main callbacks are `gpio_lmux_gpio_get`, `gpio_lmux_gpio_get_direction`, and probe.

## Control Flow
Probe counts `gpio-line-mux-states`, allocates private data with enough state storage, initializes a sleeping input-only gpiochip, acquires the mux controller and `"muxed"` GPIO, reads the state array, and registers the gpiochip. A get operation selects the state with a 100 us delay, reads the raw muxed GPIO, then deselects the mux.

## Dependencies
It depends on the mux consumer API, GPIO consumer API, platform firmware properties, and gpiolib.

## Integration Points
The OF compatible is `gpio-line-mux`. It acts as a bridge between mux-controller consumers and GPIO provider consumers, exposing each configured mux state as a distinct logical GPIO input.

## Risks
No locking is used around mux select/read/deselect, so concurrent consumers rely on the mux framework and gpiochip serialization behavior. Failure to deselect after a successful read is not retried if the read path has unusual errors. The driver rejects a missing or zero-length state property.

## Test/Build Signals
Build signals include mux consumer dependency and OF table. Runtime validation should cover property count/read failures, mux acquisition, muxed GPIO acquisition, raw value reads for each state, and `can_sleep` behavior.
