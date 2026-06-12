# Research: sources/linux/drivers/pinctrl/pinctrl-apple-gpio.c

## Purpose

`pinctrl-apple-gpio.c` implements Apple SoC pinctrl, GPIO, pinmux, and external IRQ support. It dynamically creates one pinctrl group per pin, four mux functions, a GPIO chip, and optional chained parent IRQ handling from device-tree data.

## Important APIs and Data Structures

- `struct apple_gpio_pinctrl` stores device state, MMIO base, regmap, pinctrl descriptor, gpiochip, and variable-length IRQ group data.
- Register macros describe per-pin GPIO mode, peripheral select, pull, input enable, Schmitt, interrupt group, and IRQ status registers.
- `regmap_config` provides relaxed MMIO regmap access with flat caching and raw spinlock support.
- `apple_gpio_pinctrl_ops` parses DT `pinmux` cells using Apple `APPLE_PIN()` and `APPLE_FUNC()` macros.
- `apple_gpio_pinmux_ops` exposes generic functions and uses selector 0 as GPIO.
- `apple_gpio_irqchip` implements startup, ack, mask/unmask, and trigger type setup.

## Control Flow

Probe reads `apple,npins`, maps MMIO, creates a regmap, allocates pin descriptors and names, registers pinctrl, adds one generic group per pin, and adds functions `gpio`, `periph1`, `periph2`, and `periph3` over all pins. If the DT node is an interrupt controller, it counts platform IRQs and configures a gpiochip IRQ parent per group.

DT map parsing reads each `pinmux` u32, validates the function selector against registered functions, maps the pin to its single-pin group, and adds a mux map. GPIO operations update the per-pin register fields. IRQ startup assigns group 0, forces input mode, then unmasks. The chained IRQ handler receives per-parent group data, scans pending bits for all pins in that group, and dispatches child IRQs through the gpiochip IRQ domain.

## Dependencies

The driver depends on Apple DT pinctrl bindings, OF and platform APIs, regmap MMIO, gpiolib, gpiochip IRQ infrastructure, generic pinctrl/pinmux helpers, and the internal pinctrl utilities.

## Integration Points

It binds `apple,t8103-pinctrl` and `apple,pinctrl`. It acts as a pinctrl provider for DT `pinmux` cells, a gpiolib provider, and optionally an interrupt controller with platform parent IRQs. Generic pinctrl and pinmux helper tables carry the group/function metadata.

## Risks

- `apple_gpio_register()` frees `girq->parents` and `irq_data` after `devm_gpiochip_add_data()` returns, even after assigning them into `girq`; this relies on gpiochip registration copying or consuming those arrays.
- IRQ startup hardcodes interrupt group 0 before enabling a line.
- `apple_gpio_get_reg()` returns 0 on regmap read failure, which can make failure look like a valid low/input register state.
- Pull, drive-strength, and Schmitt fields are defined but no pinconf ops expose them.

## Test/Build Signals

Build signals require Apple pinctrl DT bindings, regmap, GPIO, IRQ, and pinctrl. Runtime signals include successful probe with `apple,npins`, correct parsing of `pinmux` cells, GPIO direction/value behavior, and child IRQ delivery for edge and level trigger types.
