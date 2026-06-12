# Research: sources/linux/drivers/gpio/gpio-idio-16.c

## Purpose
This file provides a reusable GPIO/regmap library for ACCES IDIO-16 family devices. It exposes 16 fixed outputs and 16 isolated inputs, and wires input interrupts through regmap-irq.

## Important APIs/Data Structures
`struct idio_16_data` stores the regmap and cached IRQ mask. The exported API is `devm_idio_16_regmap_register`. `idio_16_reg_mask_xlate` maps logical GPIOs 0-15 to output registers and 16-31 to input registers with a four-byte stride. `idio_16_handle_mask_sync` coordinates global IRQ enable/disable when all lines are masked or unmasked.

## Control Flow
Registration validates config pointers, allocates driver data and a `regmap_irq_chip`, disables IRQs before setup, registers the regmap IRQ chip, optionally deactivates input filters, fills `gpio_regmap_config`, marks GPIOs 0-15 fixed-output, and calls `devm_gpio_regmap_register`.

## Dependencies
It depends on regmap, regmap-irq, gpio-regmap, bitmap helpers, and the local `gpio-idio-16.h` contract. The caller supplies IRQ descriptors and a parent IRQ line.

## Integration Points
The helper is exported in the `GPIO_IDIO_16` default namespace for bus-specific IDIO-16 drivers. The GPIO IRQ domain comes from `regmap_irq_get_domain`, allowing gpiolib IRQ consumers to bind to individual input lines.

## Risks
Interrupt enable behavior is global rather than per-line at the device level; mask synchronization must accurately detect transitions between all-masked and partially unmasked states. The code requires non-null regmap IRQ descriptors, so consumers without interrupt descriptors cannot register through this helper.

## Test/Build Signals
Build signals include exported symbol resolution and namespace use. Runtime tests should verify fixed output direction, input offset mapping, reg stride correctness, optional filter deactivation, IRQ disable-before-registration, and mask sync behavior when the first IRQ is unmasked or the last IRQ is masked.
