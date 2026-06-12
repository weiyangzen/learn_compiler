# Research: sources/linux/drivers/leds/leds-lm3697.c

## Purpose
`leds-lm3697.c` drives the TI LM3697 dual-bank backlight controller and maps firmware LED string groups to control banks.

## Important APIs/Data Structures
`struct lm3697` owns optional enable GPIO/regulator, I2C client, regmap, mutex, computed output-bank configuration, bank count, and flexible array of `struct lm3697_led`. Each LED has LED string indices, a LED class device, common LMU brightness/ramp data, control-bank index, and enabled state.

## Control Flow
Probe counts one or two child nodes, allocates state, initializes regmap/mutex, parses each child, and initializes the chip. Parsing gets optional enable GPIO/regulator, validates child `reg`, reads brightness resolution and ramp parameters through TI LMU common helpers, reads `led-sources`, accumulates output configuration bits, and registers each LED. Initialization toggles GPIO or resets the chip, disables both banks, writes output config, and programs ramp settings. Brightness writes lock, disable the bank for zero brightness, or write common brightness and enable the bank for nonzero brightness.

## Dependencies
The driver depends on I2C, regmap, optional GPIO/regulator frameworks, firmware properties, shared TI LMU common helpers, and LED class APIs.

## Integration Points
It binds to `ti,lm3697` and I2C ID `lm3697`. Child nodes define control bank and LED sources. The object is built from `CONFIG_LEDS_LM3697`.

## Risks
The regulator is acquired but not enabled during probe/init; remove attempts to disable it if present. The output config uses shifts based on `led-sources`, so invalid values not caught by count checks may produce bad configuration. Brightness disable uses `~ctrl_en_val` as the update value with a mask, relying on `regmap_update_bits()` masking semantics.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LM3697` maps to `leds-lm3697.o`. Tests should cover one/two bank nodes, invalid banks, too many LED sources, common brightness resolution/ramp properties, enable GPIO versus reset paths, and bank enable/disable writes.
