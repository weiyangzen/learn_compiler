# Research: sources/linux/drivers/gpio/gpio-da9052.c

## Purpose
Dialog DA9052 PMIC GPIO driver exposing 16 PMIC GPIOs with value, direction, and GPIO-to-IRQ mapping through the DA9052 MFD/regmap infrastructure.

## Important APIs and Data Structures
`struct da9052_gpio` stores the parent `struct da9052` and gpiochip. `reference_gp` defines the callback template. GPIO configuration is nibble-packed: each register controls an even and odd port with different masks and shifts.

## Control Flow
Probe gets the parent DA9052 object, copies `reference_gp`, optionally applies platform-data GPIO base, and registers the gpiochip. Direction-input writes input function, active-low, and debounce bits into the relevant nibble. Direction-output writes push-pull output configuration and initial value. Get first reads the GPIO config to determine whether to read PMIC status registers or output mode bits. `to_irq` maps GPIO offsets through `regmap_irq_get_virq()`.

## Dependencies
Depends on DA9052 MFD headers, DA9052 register helpers, regmap IRQ data from the parent, platform data, and GPIO core.

## Integration Points
Platform name and alias are `da9052-gpio`. The driver is a child of the DA9052 MFD and uses parent platform data for legacy base assignment.

## Risks
Get supports input and push-pull output cases; other modes return `-EINVAL`. Nibble encoding differs for odd and even offsets, making bit-shift correctness important. Operations can sleep through PMIC register access and set `can_sleep = true`.

## Test and Build Signals
Build requires DA9052 MFD support. Runtime signals include gpiochip registration, direction and value changes on even and odd lines, status register reads for inputs, output readback, and correct IRQ mapping from `DA9052_IRQ_GPI0 + offset`.
