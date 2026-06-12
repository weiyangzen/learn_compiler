# Research: sources/linux/drivers/gpio/gpio-ts4900.c

## Purpose
This I2C driver exposes the Technologic Systems I2C FPGA GPIO core, including TS-4900 and TS-7970 variants with different input-status bit definitions.

## Important APIs/Data Structures
`struct ts4900_gpio_priv` stores a regmap, gpiochip, and variant-specific `input_bit`. Each GPIO offset maps to an 8-bit register at the same offset, with output-enable, output-value, and input-status bits. `ts4900_regmap_config` uses 16-bit register addresses and 8-bit values.

## Control Flow
Probe reads optional `ngpios` or defaults to 32, initializes the I2C regmap, copies the template chip, records the variant input bit from match data, registers the gpiochip, and stores client data. Direction output avoids glitches by writing the requested data bit before enabling output when transitioning from input to output. Direction input clears only OE with a read-modify-write.

## Dependencies
It depends on I2C, regmap, OF/I2C matching, device properties, and gpiolib.

## Integration Points
Supported compatibles are `technologic,ts4900-gpio` and `technologic,ts7970-gpio`. Consumers interact with a sleepable I2C-backed gpiochip.

## Risks
Several `regmap_read()` calls ignore return values before using `reg`, so bus errors can produce undefined behavior. Direction/output sequencing is intentionally glitch-sensitive and should not be simplified. The TS-7970 uses the output bit as input status, so get semantics differ by compatible.

## Test/Build Signals
Build requires I2C regmap. Runtime validation should cover default and custom `ngpios`, TS4900 versus TS7970 input bits, direction transitions without output glitches, and I2C error propagation.
