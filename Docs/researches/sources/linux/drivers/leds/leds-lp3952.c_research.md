# Research: sources/linux/drivers/leds/leds-lp3952.c

## Purpose
`leds-lp3952.c` drives the TI LP3952 I2C RGB LED controller, including LED class brightness controls and a simple pattern-generator setup.

## Important APIs/Data Structures
The file uses platform-data/header structures such as `struct lp3952_led_array`, `struct lp3952_ctrl_hdl`, and `struct ptrn_gen_cmd`. It stores a regmap, enable GPIO, I2C client, and per-channel LED class devices.

## Control Flow
Probe allocates private state, asserts the `nrst` GPIO, registers a devm action to deassert it, initializes regmap, configures the chip by disabling LEDs, enabling pattern generator/active mode, and writing an initial command, then registers LED class devices for labels found in device properties. Brightness zero disables the channel. Nonzero brightness enables it and writes a two-bit current-level field into one of two max-current registers after decrementing the user brightness value.

## Dependencies
The driver depends on I2C, regmap, a required `nrst` GPIO, property-based labels for each channel, LED class APIs, and LP3952-specific register definitions from its header.

## Integration Points
It binds to I2C ID `LP3952_NAME`. LED labels are read from device properties named `blue2`, `green2`, `red2`, `blue1`, `green1`, and `red1`; only properties present are registered. The object is built from `CONFIG_LEDS_LP3952`.

## Risks
Registration returns `-ENODEV` if no label properties are present. Brightness levels are coarse, controlling 25/50/75/100 percent current rather than PWM. Probe configures the pattern generator even though class brightness operations are per-channel current controls.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LP3952` maps to `leds-lp3952.o`. Tests should cover required reset GPIO, missing/present label properties, brightness zero/nonzero register writes for both RGB groups, and initial pattern command programming.
