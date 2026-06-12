# Research: sources/linux/drivers/leds/leds-gpio.c

## Purpose
`leds-gpio.c` is the generic GPIO-backed LED driver. It supports firmware-described `gpio-leds` children and legacy platform-data GPIO LED definitions.

## Important APIs/Data Structures
`struct gpio_led_data` embeds a LED class device, GPIO descriptor, sleep/blink flags, and optional platform blink callback. `struct gpio_leds_priv` owns a flexible array of LED data. Main helpers include `create_gpio_led()`, `gpio_leds_create()`, `gpio_led_get_gpiod()`, `gpio_led_set()`, and `gpio_blink_set()`.

## Control Flow
Probe uses platform data if present; otherwise it enumerates firmware child nodes. Each LED obtains a GPIO descriptor, computes default state (`keep`, `on`, or `off`), sets LED flags from firmware/platform properties, configures the GPIO as output, registers the LED, and selects default pinctrl for the LED device. Brightness writes set the GPIO synchronously or through the blocking path depending on whether the descriptor can sleep. Shutdown turns off LEDs unless they request retain-at-shutdown.

## Dependencies
The file depends on GPIO descriptor APIs, legacy GPIO-number APIs, firmware property helpers, pinctrl, platform devices, LED class APIs, and optional platform blink callbacks.

## Integration Points
It binds to Device Tree compatible `gpio-leds` and platform alias `leds-gpio`. Board-file users can feed it via `gpio_led_platform_data` or `gpio_led_register_device()`. The object is built from `CONFIG_LEDS_GPIO`.

## Risks
The driver bridges modern descriptor-based firmware paths and legacy GPIO numbers, so active-low handling and unavailable GPIO skipping are important compatibility areas. Platform-data LEDs with unavailable GPIOs are skipped without compacting `num_leds`, which matters for shutdown iteration. Hardware blink callbacks must correctly handle `GPIO_LED_BLINK` and transitions back to fixed brightness.

## Test/Build Signals
Build signal: `CONFIG_LEDS_GPIO` maps to `leds-gpio.o`. Tests should cover firmware and platform-data paths, active-low legacy GPIOs, default-state keep/on/off, retain-state flags, blink callback interactions, and shutdown behavior.
