# Research: sources/linux/arch/m68k/coldfire/gpio.c

## Purpose
This file provides generic ColdFire GPIO primitives and, when `CONFIG_GPIOLIB` is enabled, wraps them in a Linux `gpio_chip`.

## Important APIs/Data Structures
- `__mcfgpio_get_value()`, `__mcfgpio_set_value()`: exported raw GPIO data helpers.
- `__mcfgpio_direction_input()`, `__mcfgpio_direction_output()`: exported direction helpers.
- `__mcfgpio_request()` and `__mcfgpio_free()`: trivial ownership helpers used by higher layers.
- `mcfgpio_chip`: `struct gpio_chip` exposing the full pin range through gpiolib.
- `mcfgpio_to_irq()`: maps GPIO offsets into architecture IRQ vectors when the pin falls in the interrupt-capable range.
- `mcfgpio_sysinit()`: `core_initcall()` that registers the chip.

## Control Flow
Low-level setters choose between two hardware programming models: ordinary ports use read-modify-write on data registers under IRQ disable, while set/clear-register ports use dedicated SETR/CLRR writes. Direction changes update the DDR registers under IRQ disable. If gpiolib is enabled, the wrapper methods call the exported raw helpers and `mcfgpio_sysinit()` registers the chip during core initialization.

## Dependencies
The file depends on ColdFire GPIO register-layout macros from `<asm/mcfgpio.h>` and `<asm/mcfsim.h>`, raw I/O helpers, the Linux GPIO subsystem, and optional IRQ-number macros such as `MCFGPIO_IRQ_MIN`, `MCFGPIO_IRQ_MAX`, and `MCFGPIO_IRQ_VECBASE`.

## Integration Points
Board files and drivers can use either the exported raw symbols or the generic gpiolib API once the chip is registered. QSPI chip-select handling in `device.c` is one example of an in-tree consumer path.

## Risks
The raw request/free helpers do not implement real ownership tracking, so resource conflicts are not prevented at this layer. Read-modify-write sequences rely on local IRQ disable for atomicity but do not address SMP, which matches typical m68k ColdFire assumptions but is still a design constraint.

## Test/Build Signals
- Built unconditionally in ColdFire support; the gpiolib registration path only activates with `CONFIG_GPIOLIB`.
- Runtime signals are successful `gpiochip_add_data()` and expected pin behavior through either raw or gpiolib clients.
- No self-tests exist; validation is by toggling pins, reading inputs, and using GPIO-backed IRQ mappings.
