# Research: sources/linux/drivers/leds/blink/leds-lgm-sso.c

## Purpose
This driver supports Intel Lightning Mountain Serial Shift Output hardware as both a GPIO provider and an LED provider. It exposes SSO pins as GPIO lines, registers selected pins as LED class devices, and supports hardware blinking and hardware-triggered output for configured LEDs.

## Important APIs/Data Structures
- `struct sso_led_priv` is controller state: syscon regmap, clocks, frequency tables, GPIO chip, and registered LED list.
- `struct sso_led` wraps `led_classdev`, a GPIO descriptor, parsed LED description, and list node.
- `struct sso_led_desc` stores LED properties such as pin, brightness, triggers, retention flags, hardware blink, and frequency index.
- `struct sso_gpio` embeds a `gpio_chip` and tracks SSO GPIO pin allocation and update frequency.
- Key callbacks include `sso_led_brightness_set`, `sso_led_brightness_get`, `sso_led_blink_set`, and GPIO chip methods.

## Control Flow
`intel_sso_led_probe` allocates state, gets and enables `sso` and `fpid` clocks, maps the syscon regmap, initializes GPIO hardware, registers the GPIO chip, initializes blink frequency ranks, and parses an optional `ssoled` child container. GPIO setup clears duty cycles, enables SSO groups, clears hardware trigger/blink state, sets update edge/rate, and selects shift clock rate. LED parsing walks child nodes, gets a GPIO descriptor, reads LED class properties, validates `reg`, interprets `intel,sso-hw-blink`, `intel,sso-hw-trigger`, and blink-rate properties, then registers LED class devices. Remove unregisters all LEDs, clears hardware trigger bits, and exits the regmap.

## Dependencies
The driver depends on `GPIOLIB`, `LEDS_CLASS`, `MFD_SYSCON`, device properties/OF, clock APIs, regmap, and platform driver infrastructure. Kconfig restricts it to `X86 || COMPILE_TEST`.

## Integration Points
The OF compatible is `intel,lgm-ssoled`. Parent properties include `ngpios` and `intel,sso-update-rate-hz`; LEDs are under a named `ssoled` child node. LED child properties include common LED properties, `reg`, `default-state`, `intel,sso-hw-blink`, `intel,sso-hw-trigger`, and `intel,sso-blink-rate-hz`. It integrates with consumers as both a GPIO controller and LED class provider.

## Risks
GPIO allocation is tracked by a bitmap but not guarded by an explicit lock. Hardware blink frequency is quantized to internal clock-derived ranks, so requested delays are rewritten. Hardware-triggered LEDs suppress normal trigger and retention/panic settings. Error paths call `regmap_exit` on a syscon regmap, which is notable because syscon regmaps are often shared resources.

## Test/Build Signals
Build with `CONFIG_LEDS_LGM`. Runtime signals include successful clock acquisition, GPIO chip registration with the configured `ngpio` count, LED devices created from `ssoled` children, hardware blink toggling `SSO_CON2`, hardware trigger toggling `SSO_CON3`, and GPIO set operations updating `SSO_CPU` plus `SSO_CON0_SWU` in software-update mode.
