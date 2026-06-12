# Research: sources/linux/drivers/leds/leds-lp50xx.c

## Purpose
`leds-lp50xx.c` supports TI LP5009/LP5012/LP5018/LP5024/LP5030/LP5036 RGB LED controllers using the Linux multicolor LED class.

## Important APIs/Data Structures
`struct lp50xx_chip_info` captures per-model register layout, module count, output count, bank registers, reset register, and regmap config. `struct lp50xx` owns optional enable GPIO/regulator, I2C client, regmap, mutex, chip info, and flexible array of `struct lp50xx_led`. Each LED embeds `struct led_classdev_mc`, control-bank state, and module number.

## Control Flow
Probe counts child LED nodes, allocates state, selects chip info from match data, initializes regmap, enables/resets the chip, then parses children. Each child may describe one module or a bank of modules via the `reg` property. Banked modules are programmed into LED_CFG registers. Child subnodes provide color IDs and color channel indices. Brightness writes lock the chip, write either bank or per-module brightness, then write each sub-LED intensity to bank mix or per-output color registers.

## Dependencies
The driver depends on I2C, regmap, optional GPIO/regulator APIs, firmware child/subnode parsing, LED multicolor class APIs, and mutex locking.

## Integration Points
It binds to `ti,lp50xx` model compatibles and I2C IDs. Child nodes define LED modules or banks; grandchildren define colors. The object is built from `CONFIG_LEDS_LP50XX`.

## Risks
The regulator is acquired after chip enable and is disabled on remove if present, but this file does not enable it. The single `LP5036_MAX_LED_MODULES` stack array is used for all bank parsing, so model-specific max checks are important. Color subnode parsing requires both `color` and `reg`; missing or out-of-range indices fail probe.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LP50XX` maps to `leds-lp50xx.o`. Tests should cover all chip-info layouts, banked versus single modules, LP5030/LP5036 high LED_CFG register writes, multicolor intensity writes, reset/enable/disable paths, and child color validation.
