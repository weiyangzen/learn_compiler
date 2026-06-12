# Research: sources/linux/drivers/gpio/gpio-104-dio-48e.c

## Purpose
This driver supports the ACCES 104-DIO-48E ISA GPIO board. It exposes two i8255-compatible PPIs as 48 GPIO lines, wires the board interrupt latch through regmap IRQ support, and registers the on-board i8254 counter/timer block.

## Important APIs/Data Structures
- `base[]` and `irq[]` module parameters describe ISA I/O port bases and interrupt lines.
- `struct dio48e_gpio` holds the shared raw spinlock, mapped I/O region, regmap, and saved IRQ flags.
- `regmap_config`, `regmap_range`, and `regmap_irq_chip` describe I/O-port register access and interrupt behavior.
- `i8255_regmap_config` and `i8254_regmap_config` bridge the common i8255/i8254 helpers.

## Control Flow
`dio48e_probe()` claims the ISA port range, maps it, initializes a locked regmap for DIO registers and a second regmap for the i8254 view, allocates and initializes the regmap IRQ chip, disables/clears interrupts to avoid spurious events, registers the IRQ chip, registers the i8254 timer, and finally registers the i8255 GPIO chip.

## Dependencies
It depends on ISA probing, I/O port resources, regmap MMIO in I/O-port mode, gpiolib, the local `gpio-i8255.h` helper, and the exported i8254 regmap API.

## Integration Points
The driver is built by `CONFIG_GPIO_104_DIO_48E`, uses `module_isa_driver_with_irq()`, imports `I8255` and `I8254` namespaces, and hands its IRQ domain to the i8255 GPIO registration.

## Risks
Shared locking across DIO and PIT register windows is critical because both views target the same I/O region. Incorrect module parameters can collide with other ISA devices. Interrupt masking is unusual because statusless hardware is controlled through read/write side effects.

## Test/Build Signals
Compile coverage requires `CONFIG_GPIO_104_DIO_48E` with ISA, regmap IRQ, i8255, and i8254 support. Runtime signals include successful I/O region reservation, regmap initialization, IRQ registration, and 48 named GPIO lines appearing.
