# Research: sources/linux/drivers/gpio/gpio-wm8994.c

## Purpose

This file provides gpiolib support for Wolfson WM8994-family codec GPIOs. It exposes codec GPIO registers as a sleepable gpio chip, supports request filtering for WM8958 variants, handles direction/value and drive type configuration, maps GPIO IRQs through regmap-irq, and offers debugfs reporting of alternate pin functions.

## Important APIs/Data Structures

`struct wm8994_gpio` stores the parent `struct wm8994` and embedded gpio chip. The template callbacks are `wm8994_gpio_request`, `wm8994_gpio_direction_in`, `wm8994_gpio_direction_out`, `wm8994_gpio_get`, `wm8994_gpio_set`, `wm8994_gpio_set_config`, `wm8994_gpio_to_irq`, and optional `wm8994_gpio_dbg_show`. `wm8994_gpio_fn` decodes raw function bits into human-readable alternate functions for debug output.

## Control Flow

Probe retrieves parent codec state and platform data, allocates private state, copies `template_chip`, sets `ngpio` to `WM8994_GPIO_MAX`, sets parent and base, and registers with `devm_gpiochip_add_data`. Request rejects unavailable GPIO offsets on WM8958. Direction/value callbacks update `WM8994_GPIO_1 + offset` fields. Set_config updates output configuration bits for open-drain or push-pull. IRQ mapping calls `regmap_irq_get_virq` on parent irq data.

## Dependencies

The file depends on the WM8994 MFD core, GPIO and register definitions, regmap-irq data, gpiolib, platform devices, pinconf constants, seq_file debug output, and cleanup helpers for duplicated line labels.

## Integration Points

It binds the `"wm8994-gpio"` platform child created by the WM8994 MFD. GPIO consumers see a dynamically or platform-numbered chip. IRQ consumers map via the parent `wm8994->irq_data`. Debugfs integrates through gpiolib's `dbg_show` hook when enabled.

## Risks

Variant-specific invalid pins are enforced only in the request callback, so bypass paths or stale consumers could encounter unavailable hardware. Direction output and value set are register field updates on the same register, making mask correctness important. `wm8994_gpio_fn` is debug-only but can become stale if new function encodings are added. IRQ mapping depends on initialized parent regmap irq data.

## Test/Build Signals

Build signals include `subsys_initcall(wm8994_gpio_init)`, `module_exit(wm8994_gpio_exit)`, `MODULE_ALIAS("platform:wm8994-gpio")`, and `MODULE_DESCRIPTION("GPIO interface for WM8994")`. Runtime checks should cover WM8958 request rejection, direction/value updates, open-drain and push-pull set_config, `to_irq` mapping, and debug output for GPIO function fields.
