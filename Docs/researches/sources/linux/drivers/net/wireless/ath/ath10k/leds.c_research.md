# Research: sources/linux/drivers/net/wireless/ath/ath10k/leds.c

## Purpose

This file implements optional LED class support for ath10k devices with a firmware-controllable GPIO LED pin. It registers a Linux LED class device, maps LED brightness to a WMI GPIO output level, and reinitializes the GPIO when the device starts.

## Important APIs/Data Structures

- Public entry points are `ath10k_leds_register`, `ath10k_leds_start`, and `ath10k_leds_unregister`.
- The LED callback is `ath10k_leds_set_brightness_blocking`, assigned to `ar->leds.cdev.brightness_set_blocking`.
- State is stored in `ar->leds`, including `cdev`, `wifi_led`, `label`, and `gpio_state_pin`.
- Hardware capability is gated by `ar->hw_params.led_pin`; a zero pin means LED support is skipped.

## Control Flow

- Registration returns immediately when `led_pin` is zero. Otherwise it formats a per-wiphy LED name, initializes the GPIO LED metadata as active-low with default state keep, fills the LED class device, and calls `led_classdev_register`.
- Start also returns immediately when unsupported. For supported devices it configures the firmware GPIO with no pull and disabled interrupt, then drives the LED output high as an initial/default state.
- Brightness changes take `ar->conf_mutex`, ignore requests unless the core state is `ATH10K_STATE_ON`, compute the GPIO level as `(brightness != LED_OFF) ^ active_low`, and send it through `ath10k_wmi_gpio_output`.
- Unregister mirrors registration by skipping unsupported hardware and calling `led_classdev_unregister` for supported devices.

## Dependencies

- Kernel LED subsystem APIs from `<linux/leds.h>`.
- Local ath10k headers: `core.h`, `wmi.h`, `wmi-ops.h`, and `leds.h`.
- WMI GPIO commands `ath10k_wmi_gpio_config` and `ath10k_wmi_gpio_output` are required for hardware control.
- mac80211/wiphy naming and device helpers provide the LED label and parent device.

## Integration Points

- Core lifecycle code can call register/unregister around device registration and call start after firmware is ready to accept WMI GPIO commands.
- Hardware tables in `hw.h`/`hw.c` decide whether a device exposes LED support by setting `hw_params.led_pin`.
- The Linux LED subsystem exposes the LED to userspace and triggers through `led_classdev`.
- `conf_mutex` coordinates brightness updates with other configuration and firmware state transitions.

## Risks

- GPIO output is sent only while `ar->state == ATH10K_STATE_ON`; brightness writes during restart or shutdown are silently ignored.
- The active-low calculation means hardware table polarity must be correct; wrong polarity reverses the LED.
- `ath10k_leds_start` always drives output high after configuration, so devices with different expected default polarity need matching table/configuration support.
- WMI GPIO calls assume firmware is available. Calling start too early in the lifecycle can fail at the transport or firmware-command layer even though this function returns zero.
- Registration does not set an explicit default trigger beyond `wifi_led.default_trigger`, so trigger behavior depends on how `ar->leds` was initialized elsewhere.

## Test/Build Signals

- Build signal: this file is compiled only when LED support is enabled and must match the prototypes in `leds.h`.
- Registration signal: supported devices should expose an LED named `ath10k-<wiphy>` under the LED class, while unsupported devices should create no LED and return success.
- Runtime signal: writing brightness through sysfs or a trigger should call the blocking callback and issue WMI GPIO output changes when the device is on.
- Restart signal: after firmware restart or device start, `ath10k_leds_start` should restore GPIO configuration and output state for hardware that loses GPIO configuration.
