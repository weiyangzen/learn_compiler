# Research: sources/linux/drivers/gpio/gpio-nomadik.c

## Purpose
This driver registers Nomadik/STA2X11-style GPIO banks, including the Mobileye EyeQ5 subset, as memory-mapped gpiochips with edge interrupt support. It also exposes helper functions used by `pinctrl-nomadik` for shared pinmux/GPIO state.

## Important APIs/Data Structures
The central state is `struct nmk_gpio_chip` from `<linux/gpio/gpio-nomadik.h>`, containing MMIO base, clock, bank id, edge masks, wake masks, sleep-mode state, and a `gpio_chip`. Exported low-level helpers include `__nmk_gpio_set_slpm()` and `__nmk_gpio_make_output()`. The irqchip is `nmk_irq_chip`; debugfs output is implemented by `nmk_gpio_dbg_show_one()`.

## Control Flow
`nmk_gpio_populate_chip()` finds the platform device by fwnode, reads `gpio-bank`/`ngpios`, maps resources, obtains clock/reset, and populates one bank structure. `nmk_gpio_probe()` completes GPIO callbacks, installs the shared parent IRQ handler, initializes IRQ domain settings, and registers the gpiochip. The parent IRQ handler reads interrupt status, clears invalid pending bits, and dispatches set bits into the gpio IRQ domain.

## Dependencies
The driver depends on platform bus fwnodes, MMIO GPIO register definitions from the Nomadik header, optional clocks and shared resets, the interrupt core, and optional `CONFIG_PINCTRL_NOMADIK` state sharing.

## Integration Points
It is matched by `st,nomadik-gpio` and `mobileye,eyeq5-gpio`. The Mobileye path deliberately avoids sleep and alternate-function registers. When pinctrl support is enabled, `nmk_gpio_chips[]` allows pinctrl and GPIO code to share the same bank object.

## Risks
Mobileye-compatible devices must not touch SLPM, wake, or alternate-function registers; the code uses WARN guards but future paths must preserve that split. Clock enable/disable wraps most register access, so missing clock management can break GPIO or IRQ handling. Debug output has known races with request/type/wake changes.

## Test/Build Signals
Build signals include `CONFIG_GPIO_NOMADIK`, optional `CONFIG_PINCTRL_NOMADIK`, and availability of the Nomadik GPIO header. Runtime validation should show `chip registered`, valid bank ids, working edge IRQs, and no reset/clock/populate errors.
