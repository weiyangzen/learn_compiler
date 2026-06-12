# Research: sources/linux/arch/mips/bcm63xx/gpio.c

## Purpose
Implements the BCM63xx GPIO controller, including direction, get/set, and initialization logic with SoC-specific output register handling.

## Important APIs/Data Structures
- Key functions: `bcm63xx_gpio_out_low_reg_init()`, `bcm63xx_gpio_set()`, `bcm63xx_gpio_get()`, `bcm63xx_gpio_direction_input()`, `bcm63xx_gpio_init()`
- Data structures/types: `struct gpio_chip`

## Control Flow
Low-level callbacks such as `bcm63xx_gpio_set()`, `bcm63xx_gpio_get()`, and `bcm63xx_gpio_direction_input()` manipulate register state after `bcm63xx_gpio_out_low_reg_init()` selects the proper register layout. `bcm63xx_gpio_init()` brings the controller online.

## Dependencies
- Headers: `<linux/kernel.h>`, `<linux/init.h>`, `<linux/spinlock.h>`, `<linux/platform_device.h>`, `<linux/gpio/driver.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_gpio.h>`, `<bcm63xx_io.h>`, `<bcm63xx_regs.h>`
- Representative call dependencies: `bcm63xx_gpio_out_low_reg_init()` -> `bcm63xx_get_cpu_id()`; `bcm63xx_gpio_set()` -> `BUG_ON()`, `spin_lock_irqsave()`, `bcm_gpio_writel()`, `spin_unlock_irqrestore()`; `bcm63xx_gpio_get()` -> `BUG_ON()`, `bcm_gpio_readl()`; `bcm63xx_gpio_direction_input()` -> `bcm63xx_gpio_set_direction()`

## Integration Points
Supplies the GPIO layer used by board LEDs, PHY reset lines, and workaround code.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
