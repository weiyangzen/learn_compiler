# Research: sources/linux/drivers/leds/leds-lm3532.c

## Purpose
`leds-lm3532.c` drives TI LM3532 backlight controllers with up to three control banks and LED string routing, supporting manual I2C and ALS-controlled modes.

## Important APIs/Data Structures
`struct lm3532_data` owns optional enable GPIO, regulator, I2C client, regmap, mutex, ALS data, ramp settings, and flexible array of `struct lm3532_led`. Each LED records a control bank, mode, brightness-register pointer, full-scale current, associated LED strings, and enable state. Regmap defaults describe the device register cache.

## Control Flow
Probe requires child LED nodes, allocates per-child LED state, initializes regmap/mutex, and parses the device. Parsing obtains optional enable GPIO/regulator, ramp timings, per-child `reg`, `ti,led-mode`, current, and `led-sources`. ALS mode parses parent ALS properties and writes ALS zone/config registers. Each LED is registered and initialized by configuring control mode, full-scale current, output routing, and runtime ramp. Brightness writes lock the device, enable/disable the control bank, and write the appropriate zone target register in manual mode.

## Dependencies
The driver depends on I2C, regmap, regulators, GPIO consumer APIs, firmware properties, LED class registration with init data, and mutex protection.

## Integration Points
It binds to `ti,lm3532` and I2C ID `lm3532-led`. Child nodes provide the LED class identity and routing. The object is built from `CONFIG_LEDS_LM3532`.

## Risks
Optional regulator errors are collapsed to `NULL`, which may hide real regulator lookup failures. ALS parsing can be repeated for multiple ALS-mode children and overwrites `priv->als_data`. Invalid control banks and too many LED strings are reported but some paths continue rather than failing immediately.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LM3532` maps to `leds-lm3532.o`. Tests should cover manual and ALS child modes, ramp index lookup bounds, LED source routing, full-scale current clamping, enable GPIO action cleanup, and brightness zero/nonzero transitions.
