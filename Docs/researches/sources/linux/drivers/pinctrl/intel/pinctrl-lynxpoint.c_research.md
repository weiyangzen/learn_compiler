# Research: sources/linux/drivers/pinctrl/intel/pinctrl-lynxpoint.c

## Purpose

This file implements Intel Lynxpoint-LP GPIO/pinctrl support. Unlike newer descriptor-only Intel files, it contains a custom legacy GPIO/pinctrl implementation for Lynxpoint's I/O-port register layout, while still reusing shared Intel descriptor helpers for pin ranges and generic group/function callbacks.

## Important APIs/Data Structures

- `lptlp_pins`, `lptlp_gpps`, `lptlp_communities`, and `lptlp_soc_data` describe 95 Lynxpoint-LP GPIO pins and three 32-bit bitmap-style groups.
- `LP_*` register macros define legacy bitmapped ownership, IOxAPIC routing, interrupt status/enable, and per-pin config registers.
- `lp_gpio_reg()` maps a GPIO offset to either bitmapped registers or per-GPIO `LP_CONFIG1/LP_CONFIG2` registers.
- `lptlp_pinctrl_ops`, `lptlp_pinmux_ops`, and `lptlp_pinconf_ops` implement Lynxpoint-specific debug, mux, GPIO request/free, direction, and bias configuration operations.
- `lp_irqchip` and `lp_gpio_irq_handler()` implement the GPIO IRQ path.
- `lp_gpio_probe()` is a custom probe that maps an I/O port resource with `devm_ioport_map()` and registers pinctrl/gpiochip directly.

## Control Flow

The driver binds to ACPI HIDs `INT33C7` and `INT3437`. Probe retrieves `lptlp_soc_data`, allocates `struct intel_pinctrl`, registers pinctrl with Lynxpoint-specific ops, maps the I/O resource, copies community descriptors, initializes the GPIO chip, optionally wires a parent IRQ, registers the gpiochip, and stores driver data. IRQ handling is chained from the parent interrupt when present; it scans enabled pending bits in chunks of 32 and dispatches child IRQs through the gpiochip domain.

## Dependencies

The file depends on pinctrl, pinmux, pinconf, gpiolib, irqchip, I/O port mapping, ACPI, and shared definitions from `pinctrl-intel.h`. It imports `PINCTRL_INTEL` for helpers such as `intel_get_community()`, generic group/function accessors, and `intel_gpio_add_pin_ranges()`.

## Integration Points

The driver integrates with gpiolib as a 95-line GPIO chip and with pinctrl through `lptlp_pinctrl_desc`. GPIO range registration reuses the shared Intel helper. ACPI owns the binding, and optional platform IRQ resources enable interrupt support. PM resume re-enables input sensing for requested GPIOs because some hardware clears it across suspend.

## Risks

This path is register-layout-specific and does not use `intel_pinctrl_probe()`. It maps I/O ports rather than MMIO resources, so applying modern Intel core assumptions here would be wrong. ACPI-owned pins are rejected for IRQ use, and IOxAPIC-routed pins warn if configured as output. `lp_gpio_request_enable()` appears intended to force GPIO mode when needed, making firmware configuration assumptions important. Interrupt mask/unmask callbacks are empty while enable/disable perform register updates, so IRQ behavior depends on gpiolib using the enable/disable path correctly.

## Test/Build Signals

Build should cover the custom pinctrl/gpio/irq ops and `PINCTRL_INTEL` helper imports. Runtime checks should bind `INT33C7` or `INT3437`, map the I/O port resource, expose 95 GPIOs, validate pin debug output, test bias pull-up/down/disable, test GPIO direction and value operations, verify IRQ delivery for non-ACPI-owned pins, and confirm resume re-enables input sensing for requested GPIOs.
