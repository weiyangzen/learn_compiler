# Research: sources/linux/drivers/leds/leds-is31fl32xx.c

## Purpose
`leds-is31fl32xx.c` supports multiple ISSI/SI-EN IS31FL32xx I2C LED controller variants, from 3-channel 12-bit devices to 36-channel 8-bit devices.

## Important APIs/Data Structures
`struct is31fl32xx_chipdef` describes channel count, register addresses, PWM layout, brightness resolution, and optional reset/shutdown functions. `struct is31fl32xx_priv` holds the chip definition, I2C client, LED count, and flexible array of `struct is31fl32xx_led_data`. Custom reset/shutdown helpers handle IS31FL3216 and IS31FL3293 differences.

## Control Flow
Probe selects chip definition from match data, counts available child nodes, allocates state, parses/registers each child LED, then initializes chip registers. Brightness writes compute the correct PWM register offset, write either one 8-bit PWM value or two 12-bit registers, then poke the chip-specific update register. Removal resets registers.

## Dependencies
The file depends on I2C SMBus byte writes, Device Tree child parsing, LED init-data registration, and chip-specific register maps.

## Integration Points
It binds to compatibles including `issi,is31fl3293`, `issi,is31fl3236[a]`, `issi,is31fl3235`, `issi,is31fl3218`, `issi,is31fl3216`, and SI-EN aliases. Child nodes provide one-based `reg`; optional `led-max-microamp` is used by the IS31FL3293 current-level setup. The object is built from `CONFIG_LEDS_IS31FL32XX`.

## Risks
There is no mutex around brightness writes by design; the code relies on read-only configuration and I2C bus serialization. IS31FL3293 current computation uses chip-specific scaling and must align with hardware limits. Duplicate channel detection depends on `priv->num_leds` during parsing, before incrementing after registration.

## Test/Build Signals
Build signal: `CONFIG_LEDS_IS31FL32XX` maps to `leds-is31fl32xx.o`. Tests should cover all chipdef variants, 8-bit versus 12-bit brightness writes, reversed PWM registers for 3216, duplicate child channel rejection, optional 22 kHz PWM configuration, and reset on remove.
