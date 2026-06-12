# Research: sources/linux/drivers/gpio/gpio-sl28cpld.c

## Purpose
`gpio-sl28cpld.c` exposes Kontron SL28 CPLD GPIO, GPI, and GPO blocks using the generic gpio-regmap helper. Full GPIO blocks optionally support interrupts through regmap-irq.

## Important APIs/data structures
The driver uses `enum sl28cpld_gpio_type` to distinguish bidirectional GPIO, input-only GPI, and output-only GPO variants. `sl28cpld_gpio_irqs` describes eight regmap IRQ lines. `sl28cpld_gpio_probe()` fills `struct gpio_regmap_config` based on device type and register base.

## Control flow
Probe verifies a parent device exists, obtains match-data type, reads the `reg` property as the CPLD register base, gets the parent's regmap, and fills an 8-line gpio-regmap config. Bidirectional GPIO uses input, output, and direction registers and may call `sl28cpld_gpio_irq_init()` when `interrupt-controller` is present. GPI configures only a data register; GPO configures only a set/output register. Finally, the driver registers the GPIO provider with `devm_gpio_regmap_register()`.

## Dependencies
The driver depends on an MFD parent providing a regmap, platform OF matching, gpio-regmap, optional regmap IRQ support, and platform IRQ resources when interrupt-controller mode is used.

## Integration points
Compatibles are `kontron,sl28cpld-gpio`, `kontron,sl28cpld-gpi`, and `kontron,sl28cpld-gpo`. For full GPIO interrupt-controller nodes, a regmap IRQ domain is attached to the gpio-regmap config.

## Risks
The `reg` property is mandatory and is treated as a register offset into the parent regmap. Direction register base may be zero, so the code uses `GPIO_REGMAP_ADDR()` to preserve valid zero offsets. Interrupt support is only initialized for full GPIO flavor, not GPI/GPO. Regmap IRQ setup depends on shared IRQ flags and correct IP/IE register semantics.

## Test/build signals
Build coverage should include gpio-regmap and regmap IRQ paths. Runtime tests should cover each compatible, missing parent/regmap failure, required `reg` property, bidirectional direction/get/set, input-only and output-only constraints, optional interrupt-controller registration, and IRQ delivery/ack/unmask through regmap IRQ registers.
