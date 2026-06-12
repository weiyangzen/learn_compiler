# Research: sources/linux/drivers/gpio/gpio-mvebu.c

## Purpose
This built-in platform driver supports Marvell EBU GPIO controllers across Orion, Dove, Kirkwood, Discovery, Armada 370/XP, and Armada 8K variants. It provides GPIO, IRQ, suspend/resume, debugfs reporting, and optional PWM support over GPIO blink hardware.

## Important APIs/Data Structures
`struct mvebu_gpio_chip` stores the gpiochip, main and per-CPU regmaps, register offset, IRQ domain, SoC variant, optional clock, optional `struct mvebu_pwm`, and saved PM registers. `struct mvebu_pwm` stores PWM regmap/offset, clock rate, reserved GPIO descriptor, lock, and saved blink duration state. Variant-specific helpers select edge cause, edge mask, and level mask registers for Orion, MV78200, Armada XP, and Armada 8K.

## Control Flow
`mvebu_gpio_probe()` determines SoC variant and IRQ availability, reads `ngpios` and OF alias ID, optionally enables a clock, configures gpiochip callbacks, maps registers either directly or through parent syscon for Armada 8K, masks and clears interrupts, registers the gpiochip, optionally registers a PWM chip, then creates an IRQ domain and generic irq chips when parent IRQs exist. GPIO direction consults pinctrl before changing hardware direction, output disables blink before writing output value, and input reads apply polarity. The chained IRQ handler combines level and edge causes, flips polarity for both-edge emulation, and dispatches mapped child IRQs.

## Dependencies
The driver depends on OF, platform resources, regmap, syscon for Armada 8K, clocks, pinctrl GPIO direction checks, IRQ domains/generic chips, optional PWM, and gpiolib. It matches multiple `marvell,*-gpio` compatibles.

## Integration Points
The gpiochip base is derived from the OF `gpio` alias times 32 for legacy numbering. IRQs are grouped by parent lines, up to four parent interrupts covering eight GPIOs each. Optional PWM support reserves GPIO descriptors from the same gpiochip and uses blink counter registers. Debugfs output reports requested lines, direction, active polarity, blink, and IRQ mask/cause state.

## Risks
Both-edge IRQ support is emulated by polarity flipping and is explicitly race-prone. The probe calls `devm_gpiochip_add_data()` without checking its return value before optional PWM/IRQ setup, which can hide registration failure. Armada XP per-CPU register handling depends on `smp_processor_id()` in register accessor helpers. Clock enable lacks a matching explicit disable in the visible probe/remove flow because the driver is built-in/devm oriented.

## Test/Build Signals
Build with Marvell EBU platform support, regmap, pinctrl, gpiolib, IRQ domains, and optionally PWM/DEBUG_FS. Runtime validation includes compatible-specific register mapping, GPIO direction/value behavior through pinctrl, IRQ delivery for edge and level modes, suspend/resume state restoration, optional PWM period/duty behavior, and debugfs state consistency.
