# Research: sources/linux/drivers/gpio/gpio-max7360.c

## Purpose
This platform driver exposes MAX7360 MFD GPIO functions through gpio-regmap. It supports two child functions: true GPIO ports with optional interrupt-controller support, and keypad column pins repurposed as general-purpose outputs.

## Important APIs/Data Structures
`struct max7360_gpio_plat_data` distinguishes `MAX7360_GPIO_PORT` from `MAX7360_GPIO_COL`. `max7360_gpio_reg_mask_xlate` maps GPIO output writes either to per-line PWM duty-cycle registers or bit registers. A local `regmap_irq` array and custom `handle_mask_sync` support per-port interrupts.

## Control Flow
Probe gets the parent regmap and match data. For port GPIOs, it optionally creates a regmap IRQ chip when `interrupt-controller` is present and applies optional constant-current output configuration. For GPO/keypad-column mode, it computes available GPOs from the parent `keypad,num-columns` property, programs the column/GPO split, and installs a valid mask. Finally it calls `devm_gpio_regmap_register`.

## Dependencies
It depends on the MAX7360 MFD register definitions, parent regmap, gpio-regmap, regmap-irq, firmware properties, and platform OF matching.

## Integration Points
OF compatibles are `maxim,max7360-gpo` and `maxim,max7360-gpio`. Interrupt mode uses the parent fwnode IRQ named `inti`, while keypad-column GPO mode derives availability from the parent keypad configuration.

## Risks
GPO availability depends on a parent property; missing `keypad,num-columns` fails GPO setup. GPIO output uses PWM duty-cycle registers with a full-byte mask, so value semantics are register-translation-specific. The interrupt mask sync loops over all GPIOs and writes per-port configuration registers.

## Test/Build Signals
Build signals include gpio-regmap and MAX7360 MFD dependencies. Runtime tests should cover both compatibles, valid-mask calculation for keypad columns, constant-current property writes, interrupt-controller setup, IRQ mask sync, PWM-register output translation, and parent IRQ lookup failures.
