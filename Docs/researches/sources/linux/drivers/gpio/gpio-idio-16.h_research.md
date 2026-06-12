# Research: sources/linux/drivers/gpio/gpio-idio-16.h

## Purpose
This header defines the configuration contract for the ACCES IDIO-16 shared GPIO/regmap helper. It lets concrete IDIO-16 device drivers pass bus-specific regmap and interrupt data into the common implementation.

## Important APIs/Data Structures
`struct idio_16_regmap_config` includes parent device, regmap, regmap IRQ descriptors, descriptor count, parent IRQ number, a `no_status` flag, and a `filters` flag. The public function is `devm_idio_16_regmap_register`.

## Control Flow
The header contains declarations only. Control is implemented by `gpio-idio-16.c`, which interprets the configuration, builds a regmap IRQ chip, and registers the gpio-regmap instance.

## Dependencies
It forward-declares `struct device`, `struct regmap`, and `struct regmap_irq`, keeping include overhead low for consumers.

## Integration Points
Consumers provide regmap IRQ descriptors describing the individual IDIO-16 interrupt lines. The `filters` flag controls whether the shared helper writes the hardware register that deactivates input filters.

## Risks
The config requires valid interrupt descriptors and a parent IRQ, so consumers must ensure these are initialized before calling the helper. Mismatched descriptor counts or incorrect `no_status` use can create a GPIO IRQ domain that does not reflect hardware behavior.

## Test/Build Signals
Build validation comes from consumers compiling against this declaration and linking to the exported helper. Review signals include correct parent/regmap ownership, accurate regmap IRQ arrays, and explicit decisions on `no_status` and `filters` per hardware variant.
