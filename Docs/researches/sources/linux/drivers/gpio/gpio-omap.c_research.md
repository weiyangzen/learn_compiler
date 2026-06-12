# Research: sources/linux/drivers/gpio/gpio-omap.c

## Purpose
This driver supports OMAP GPIO banks across OMAP2/3/4 and MPUIO variants. It provides GPIO, IRQ, debounce, wakeup, runtime PM, CPU PM, and context save/restore behavior for memory-mapped GPIO banks.

## Important APIs/Data Structures
`struct gpio_bank` is the main state container: MMIO base, register-offset table, irq number, usage masks, saved context, debounce clock state, spinlocks, gpiochip, CPU PM notifier, suspend flags, and SoC-specific callbacks. `struct gpio_regs` caches hardware context. Register layouts are supplied by `struct omap_gpio_reg_offs` instances and platform data.

## Control Flow
Probe selects platform data or OF match data, maps registers, prepares the optional debounce clock, enables runtime PM, initializes hardware, registers the gpiochip and irqchip, requests the bank IRQ, and installs a CPU PM notifier. GPIO request/free updates module usage and runtime PM. IRQ setup programs trigger registers, wake registers, and direction. The bank IRQ handler repeatedly reads pending enabled bits, clears edge interrupts before dispatch, toggles special edge hardware when needed, and calls the gpio IRQ domain.

## Dependencies
The driver depends on OMAP platform register definitions, runtime PM, CPU PM notifier support, clocks, GPIO/pinctrl generic config, and IRQ core helpers.

## Integration Points
It registers early via `postcore_initcall()` because board initialization may need GPIOs. Device-tree compatibles select OMAP2/3/4 register layouts. MPUIO is represented through a companion platform device and special PM ops. Debounce is exposed through `PIN_CONFIG_INPUT_DEBOUNCE`.

## Risks
Most risk is in power management: context loss detection, debounce clock gating, wake register correlation, and software IRQ generation for non-wakeup GPIOs after resume. IRQ trigger programming differs by SoC register model. Usage masks (`mod_usage`, `irq_usage`) must remain consistent or modules can be gated while active.

## Test/Build Signals
Build requires OMAP platform headers and GPIO/PM/IRQ support. Runtime validation should cover GPIO request/free, input/output, debounce, all supported IRQ trigger types, suspend/resume with context loss, CPU cluster PM entry/exit, and absence of `gpio irq... while runtime suspended?` warnings.
