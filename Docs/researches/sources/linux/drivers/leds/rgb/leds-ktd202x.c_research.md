# Research: sources/linux/drivers/leds/rgb/leds-ktd202x.c

## Purpose
This I2C/regmap driver supports Kinetic KTD2026 and KTD2027 RGB/white LED controllers. It can register individual channels or multicolor LEDs and supports hardware blinking through PWM1 timing.

## Important APIs/Data Structures
`struct ktd202x` stores the mutex, `vin`/`vio` regulators, device, regmap, enabled flag, chip channel count, and flexible LED array. `struct ktd202x_led` uses a union of single-color `led_classdev` and multicolor `led_classdev_mc`. Register defaults define reset, timing, channel control, and current registers.

## Control Flow
Probe counts child nodes, allocates state, initializes regmap and mutex, reads chip channel count from match data, enables regulators for setup, resets the chip, registers firmware-defined LEDs, then disables regulators until needed. Single brightness and multicolor brightness callbacks update class brightness, lock the chip, compute subled brightnesses, enable the chip if needed, update current and channel mode registers, and disable the chip when no LED remains active. Blink callbacks set default timing, ensure brightness is nonzero, convert requested delays to hardware period/on-time values, and switch selected channels to PWM1 mode.

## Dependencies
The driver depends on I2C, regmap I2C, regulator bulk APIs, LED class, LED multicolor class, firmware node parsing, mutexes, and OF/I2C match tables.

## Integration Points
Child nodes can be single LEDs or RGB multicolor nodes. For multicolor nodes, grandchildren define channel `reg` and `color`. Regulator supplies `vin` and `vio` must be described. LED core calls brightness and blink callbacks.

## Risks
`ktd202x_chip_in_use()` uses class brightness fields, so state accuracy depends on callbacks updating brightness consistently. In `ktd202x_brightness_set()`, the chip is enabled only if it is already in use before applying new brightness, which deserves careful runtime validation for first-on transitions. Multicolor channel parsing allows color property omission to leave undefined color data in some paths. Blink mode is inferred from the first active channel, which can be ambiguous for mixed channel states.

## Test/Build Signals
Build with I2C, REGMAP_I2C, regulators, and multicolor LED class. Runtime tests should verify KTD2026 versus KTD2027 channel limits, regulator enable/disable transitions, single and RGB DT layouts, default reset state, brightness current writes, blink timing quantization, and shutdown reset.
