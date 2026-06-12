# Research: sources/linux/drivers/leds/leds-pwm.c

## Purpose
This file implements the generic `pwm-leds` platform driver. It exposes child firmware nodes as LED class devices whose brightness is translated into PWM duty cycle, with optional active-low polarity and optional enable GPIO support.

## Important APIs/Data Structures
`struct led_pwm` holds firmware-derived static configuration: name, active-low flag, default state, and maximum brightness. `struct led_pwm_data` is per-LED runtime state containing the `led_classdev`, `pwm_device`, cached `pwm_state`, optional enable GPIO, and active-low flag. `struct led_pwm_priv` stores a flexible array of LED instances. Key APIs are `devm_fwnode_pwm_get()`, `pwm_init_state()`, `pwm_get_state()`, `pwm_apply_might_sleep()`, `devm_fwnode_gpiod_get()`, and `devm_led_classdev_register_ext()`.

## Control Flow
`led_pwm_probe()` counts child nodes, allocates `led_pwm_priv`, and calls `led_pwm_create_fwnode()`. Each child is parsed for `label`, `active-low`, `max-brightness`, and default state, then `led_pwm_add()` requests the PWM, initializes or preserves the PWM state, computes initial brightness, configures the optional enable GPIO, registers the LED class device, and applies the initial PWM state unless the default state is keep. Runtime brightness changes enter `led_pwm_set()`, which scales brightness to duty cycle and applies the updated PWM state.

## Dependencies
The driver depends on the LED class, platform bus, firmware node/property APIs, PWM framework, and GPIO descriptor API. Device tree matching uses compatible `pwm-leds`.

## Integration Points
Firmware child nodes provide LED naming and PWM bindings. The LED core calls `brightness_set_blocking`; suspend/resume behavior is mediated through `LED_CORE_SUSPENDRESUME` and `LED_SUSPENDED`. The optional `enable` GPIO is asserted whenever brightness is nonzero.

## Risks
If `max-brightness` is omitted it remains zero, which can make duty scaling unsafe unless bindings guarantee it. Active-low duty inversion depends on a valid PWM period. Keeping PWM enabled to preserve inactive level can leave LEDs on during suspend edge cases, as noted in the code. `gpiod_direction_output()` return value is ignored.

## Test/Build Signals
Build coverage comes from enabling the generic PWM LED driver and compiling against PWM/GPIO/LED APIs. Useful runtime checks are booting a `pwm-leds` DT node, verifying default states `on`, `off`, and `keep`, testing active-low polarity, and confirming suspend/resume does not leave unexpected brightness.
