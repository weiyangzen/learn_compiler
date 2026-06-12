# Research: sources/linux/drivers/leds/flash/leds-aat1290.c

## Purpose
This platform driver supports the Skyworks AAT1290 flash LED regulator. It drives flash and movie/torch mode through two GPIO lines using an AS2Cwire-like pulse protocol, exposes the device through the LED flash class, and optionally registers a V4L2 flash subdevice.

## Important APIs/Data Structures
- `struct aat1290_led` stores platform state, GPIOs, mutex, LED flash class device, V4L2 handle, and current scale.
- `struct aat1290_led_config_data` stores parsed maximum movie current, flash current, timeout, brightness limit, and external-strobe support.
- `aat1290_as2cwire_write` pulses the `enset` GPIO to program register-like addresses and values.
- LED callbacks include `aat1290_led_brightness_set`, `aat1290_led_flash_strobe_set`, and `aat1290_led_flash_timeout_set`.
- V4L2 helpers map movie-mode intensity to LED brightness and optionally switch pinctrl between host and ISP strobe sources.

## Control Flow
Probe allocates state, claims `flen` and `enset` GPIOs, parses the first available child node for `led-max-microamp`, `flash-max-microamp`, and `flash-max-timeout-us`, derives a nonlinear movie-current scale from flash current, initializes flash timeout limits, and registers `led_classdev_flash`. It then initializes V4L2 config and calls `v4l2_flash_init`. Runtime torch brightness programs movie mode and current scale through GPIO pulses; strobe setup applies the cached timeout and drives flash enable state.

## Dependencies
The driver depends on `GPIOLIB`, `OF`, `PINCTRL`, platform devices, LED flash class, and optional `V4L2_FLASH_LED_CLASS`. Kconfig allows build coverage with `COMPILE_TEST` for GPIO.

## Integration Points
The OF compatible is `skyworks,aat1290`. Required resources include `flen` and `enset` GPIOs, one LED child node, `flash-max-microamp`, and `flash-max-timeout-us`; `led-max-microamp` is optional and defaults indirectly through the current scale. Pinctrl states `isp` and `host` are used when external strobe is available.

## Risks
The timeout setter intentionally does not program hardware because writing the safety timer can spuriously enable torch mode; future changes must preserve that behavior. Current scaling is nonlinear and depends on valid flash-current limits. External-strobe support depends on pinctrl availability and state names. Missing required child properties fail probe.

## Test/Build Signals
Build with `CONFIG_LEDS_AAT1290`. Runtime signals include successful GPIO acquisition, LED flash sysfs attributes, V4L2 subdevice creation when enabled, movie-mode brightness translating to AS2Cwire pulses, and strobe operations toggling `flen` with timeout programming applied in `strobe_set`.
