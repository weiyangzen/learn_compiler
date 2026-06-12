# Research: sources/linux/drivers/leds/leds-lp8788.c

## Purpose
This file implements the LP8788 MFD keyboard-backlight LED driver. It exposes one LED class device backed by one LP8788 ISINK current sink and PWM register.

## Important APIs/Data Structures
`struct lp8788_led` stores the parent `struct lp8788`, a mutex, the LED class device, selected ISINK number, and cached on/off state. `struct lp8788_led_config` captures scale, ISINK number, and output-current code, with `default_led_config` selecting ISINK3 at 100 mA scale. `lp8788_led_init_device()` programs current scale and output-current fields through LP8788 MFD helpers. `lp8788_brightness_set()` writes PWM brightness and toggles ISINK enable state.

## Control Flow
The platform driver probes under the LP8788 MFD parent. Probe allocates `lp8788_led`, gets parent data, chooses platform-data or default LED name/configuration, initializes the mutex, programs ISINK scale/current, and registers a managed LED class device. Brightness calls lock the LED, validate that the selected ISINK is one of ISINK1-3, write the PWM register for that ISINK, and update the ISINK enable bit only when brightness crosses zero.

## Dependencies
The driver depends on the LP8788 MFD core, LP8788 ISINK definitions (`lp8788_iout_addr`, `lp8788_iout_mask`, `lp8788_pwm_addr`, and constants), platform devices, LED class registration, and mutexes.

## Integration Points
The parent MFD provides register access through `lp8788_write_byte()` and `lp8788_update_bits()`, plus optional `led_pdata`. User space sees a single LED, defaulting to `keyboard-backlight` unless platform data supplies another name. The platform alias is `lp8788-keyled`.

## Risks
Only ISINK1-3 are accepted in brightness writes; invalid platform data can pass initialization but later return `-EINVAL` on brightness changes. The default config object is static and is mutated when platform data is present, so repeated probes with different pdata would share modified defaults. No device-tree parsing is present in this file.

## Test/Build Signals
Build coverage requires LP8788 MFD and ISINK headers. Runtime signals include successful platform probe under `LP8788_DEV_KEYLED`, LED class registration, PWM register changes for brightness, and ISINK enable bit updates on zero/nonzero brightness transitions.
