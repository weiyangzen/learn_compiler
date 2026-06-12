# Research: sources/linux/drivers/gpio/gpio-davinci.c

## Purpose
TI DaVinci/Keystone GPIO controller driver with MMIO GPIO operations, banked or unbanked interrupt support, and suspend/resume context save.

## Important APIs and Data Structures
`struct davinci_gpio_controller` stores the gpiochip, IRQ domain, spinlock, per-bank register pointers, platform IRQs, context, and unbanked IRQ count. `struct davinci_gpio_regs` models each bank's register layout. IRQ setup uses `davinci_gpio_irq_ops`, `gpio_irqchip`, and direct parent irqchip adaptation for unbanked mode.

## Control Flow
Probe reads `ti,ngpio` and `ti,davinci-gpio-unbanked`, maps MMIO, collects parent IRQs, initializes GPIO callbacks and bank register bases, registers the gpiochip, and calls `davinci_gpio_irq_setup()`. GPIO direction updates the direction register under lock; set uses set/clear registers. IRQ setup either creates a legacy domain and chained handlers for 16-line banks, or uses direct AINTC IRQs for unbanked lines. Suspend saves direction, output, edge configuration, and BINTEN; resume restores them.

## Dependencies
Depends on platform properties, clocks, PM runtime-adjacent clock enable, IRQ domains, chained IRQ support, OF match data, and generic GPIO/pinctrl request helpers under OF.

## Integration Points
Compatible strings include `ti,keystone-gpio`, `ti,am654-gpio`, and `ti,dm6441-gpio`. The driver registers via `postcore_initcall` so platform code can use GPIOs early.

## Risks
Global `gpio_base` and fixed `offset_array` assume known register layouts and maximum bank count. Unbanked IRQ mode mutates an existing parent irqchip copy to provide GPIO trigger programming. Banked IRQs support edge triggers only. Context save clears interrupt status after the loop using the last bank pointer.

## Test and Build Signals
Build requires IRQ domain, clock, PM sleep, and platform property support. Runtime tests should cover GPIO direction/value, both banked and unbanked interrupt modes, trigger programming, BINTEN setup, and suspend/resume restoration.
