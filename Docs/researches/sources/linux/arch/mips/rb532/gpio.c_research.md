# Research: sources/linux/arch/mips/rb532/gpio.c

## Purpose
Implements the platform GPIO controller wiring and exposes it to the generic GPIO subsystem. The implementation is organized around entry points like `rb532_set_bit`, `rb532_get_bit`, `rb532_gpio_get`, `rb532_gpio_set`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `rb532_set_bit`, `rb532_get_bit`, `rb532_gpio_get`, `rb532_gpio_set`, `rb532_gpio_direction_input`, `rb532_gpio_direction_output`, `rb532_gpio_to_irq`, `rb532_gpio_set_ilevel`. important local structures include `rb532_gpio_chip`, `resource`. exported symbols include `rb532_gpio_set_ilevel`, `rb532_gpio_set_istat`, `rb532_gpio_set_func`. notable register or flag macros include `GPIOBASE`, `GPIOFUNC`, `GPIOCFG`, `GPIOD`, `GPIOILEVEL`.

## Control Flow
Entry into the file is visible through init hooks such as `arch_initcall(rb532_gpio_init)`. Initialization registers the GPIO chip, after which per-pin direction, read, write, and IRQ translation helpers carry the runtime flow.

## Dependencies
Direct dependencies include `linux/kernel.h`, `linux/init.h`, `linux/types.h`, `linux/export.h`, `linux/spinlock.h`, `linux/platform_device.h`, `linux/gpio/driver.h`, `asm/mach-rc32434/rb.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `arch_initcall(rb532_gpio_init)`; cross-file linkage is provided by exported symbols `rb532_gpio_set_ilevel`, `rb532_gpio_set_istat`, `rb532_gpio_set_func`.

## Risks
GPIO register direction and function muxing are board-specific, so mistakes can break unrelated devices that share pins. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/kernel.h`, `linux/init.h`, `linux/types.h`, `linux/export.h`, plus init-hook registration through `arch_initcall(rb532_gpio_init)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
