# Research: sources/linux/drivers/leds/leds-an30259a.c

## Purpose
This I2C driver supports the Panasonic AN30259A three-channel LED controller. It provides per-channel LED class devices with brightness and hardware blink support.

## Important APIs/Data Structures
`struct an30259a` holds the I2C client, mutex, regmap, and fixed array of `struct an30259a_led`. Each LED stores its firmware node, channel number, default state, and `led_classdev`. Register macros describe reset, LED enable/slope, current, and timing registers.

## Control Flow
Probe allocates state, initializes the regmap, parses child firmware nodes in `an30259a_dt_init()`, sets up each class device, initializes default state, and registers with `devm_led_classdev_register_ext()`. Brightness setting clears slope mode, updates the enable bit, and writes current. Blink setting derives timing fields from requested delays, writes duty/delay/slope registers, and enables slope mode. Default state can be `on`, `keep`, or off.

## Dependencies
It depends on I2C, OF/fwnode properties, regmap, mutexes, and the LED class.

## Integration Points
Firmware child nodes provide channel ids, naming, triggers, and default-state. User space interacts through normal brightness and blink trigger paths; the LED core calls `blink_set` when a trigger requests blinking.

## Risks
Blink timing is quantized to 500 ms units with a maximum of 7500 ms, so requested delays may be rejected or approximated. Register writes are serialized by the chip mutex; missing coverage would risk mixed brightness/blink state across channels.

## Test/Build Signals
Build with I2C/regmap/LED class enabled is the first signal. Runtime validation should cover three child nodes, invalid channel rejection, default-state keep/on/off behavior, brightness transitions, blink timing limits, and clean devres cleanup.
