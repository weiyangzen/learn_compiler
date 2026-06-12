# Research: sources/linux/drivers/gpio/gpio-regmap.c

## Purpose
`gpio-regmap.c` implements a generic GPIO provider backed by a regmap. It lets other drivers expose simple register-mapped GPIO blocks without writing full gpiolib plumbing.

## Important APIs/data structures
`struct gpio_regmap` stores the parent device, regmap, gpiochip, register stride, GPIOs per register, data/set/clear/direction register bases, optional fixed-output bitmap, optional regmap IRQ state, an offset-to-register translation callback, and caller driver data. Public APIs are `gpio_regmap_register()`, `gpio_regmap_unregister()`, `devm_gpio_regmap_register()`, and `gpio_regmap_get_drvdata()`. `struct gpio_regmap_config` supplies all registration parameters.

## Control flow
Registration validates that at least a data or set register exists, that direction registers are only used with both data and set registers, and that input and output direction register modes are not mixed. It allocates state, fills `gpio_chip` callbacks, derives `ngpio` if absent, copies fixed-output direction data, defaults `ngpio_per_reg` and register stride, selects the translation callback, and registers the chip. Optional regmap IRQ support creates a regmap IRQ chip and attaches its domain to the gpiochip, otherwise an externally supplied IRQ domain can be attached. GPIO get/set operations translate offsets to register/mask pairs and use regmap reads, updates, write-bits, or set/clear writes depending on register topology.

## Dependencies
The helper depends on gpiolib, regmap, optional `CONFIG_REGMAP_IRQ`, bitmap allocation, firmware node support, and the internal `gpiolib.h` helper for irq-domain attachment.

## Integration points
Consumer drivers instantiate this helper for MFDs, CPLDs, and similar register blocks. It integrates with gpiolib request/free, optional valid-mask initialization, optional fixed-direction output masks, regmap IRQ domains, and devres cleanup.

## Risks
Config validation is strict but still relies on callers to describe register semantics accurately. Shared data/set registers require bypassed reads or write-bits to avoid corrupting caches with input values. Direction handling cannot support both dir-in and dir-out registers simultaneously. Optional regmap IRQ teardown must match registration; `gpio_regmap_unregister()` handles this only for instances created through the helper.

## Test/build signals
Build signals include exported-symbol consumers and optional `CONFIG_REGMAP_IRQ` compilation. Runtime tests should cover data-only, output-only, data-plus-set, set-plus-clear, direction-in, direction-out, fixed-direction-output, custom `reg_mask_xlate`, devm cleanup, and IRQ-domain attachment paths.
