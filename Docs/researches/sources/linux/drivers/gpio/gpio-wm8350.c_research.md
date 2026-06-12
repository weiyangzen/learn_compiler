# Research: sources/linux/drivers/gpio/gpio-wm8350.c

## Purpose

This file implements gpiolib support for the Wolfson WM8350 PMIC. It exposes 13 GPIO lines through a sleepable gpio chip and maps GPIO interrupts to the parent PMIC IRQ base when available.

## Important APIs/Data Structures

`struct wm8350_gpio_data` stores the parent `struct wm8350` and embedded gpio chip. The `template_chip` supplies callbacks for direction input, direction output, get, set, and `to_irq`. Hardware access is through WM8350 core helpers such as `wm8350_set_bits`, `wm8350_clear_bits`, and `wm8350_reg_read` against `WM8350_GPIO_CONFIGURATION_I_O` and `WM8350_GPIO_LEVEL`.

## Control Flow

Probe fetches the parent WM8350 and optional platform data, allocates private state, copies the template chip, sets `ngpio` to 13, chooses the legacy platform base or dynamic base, and registers with `devm_gpiochip_add_data`. Direction input sets the corresponding direction bit. Direction output clears the bit and then calls the set callback because direction and value cannot be updated atomically. `to_irq` returns an offset from `wm8350->irq_base` or `-EINVAL` if no IRQ base exists.

## Dependencies

The driver depends on the WM8350 MFD core, WM8350 GPIO register definitions, gpiolib, platform devices, optional platform data, and module init ordering via `subsys_initcall`.

## Integration Points

It binds platform devices named `"wm8350-gpio"` created by the PMIC MFD. GPIO consumers use the registered chip; IRQ consumers rely on the parent PMIC's static `irq_base` convention rather than an irq domain.

## Risks

Output direction programming can glitch because value is written after direction changes. `to_irq` cannot work if the parent did not supply `irq_base`. Static GPIO base platform data is legacy and can conflict if misconfigured. All operations can sleep because PMIC register access is not MMIO-local.

## Test/Build Signals

Build signals are `subsys_initcall(wm8350_gpio_init)`, `module_exit(wm8350_gpio_exit)`, `MODULE_ALIAS("platform:wm8350-gpio")`, and `MODULE_DESCRIPTION("GPIO interface for WM8350 PMICs")`. Runtime checks should verify 13-line registration, direction/value bit behavior, error propagation from register helpers, and `to_irq` behavior with and without an IRQ base.
