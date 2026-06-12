# Research: sources/linux/drivers/leds/leds-lm3533.c

## Purpose
`leds-lm3533.c` is a child platform driver for LM3533 low-voltage LED control banks. It provides brightness, readback, hardware blink patterns, and several per-LED sysfs controls.

## Important APIs/Data Structures
`struct lm3533_led` contains the parent `struct lm3533`, a `struct lm3533_ctrlbank`, LED class device, ID, mutex, and flags. It uses MFD helper APIs such as `lm3533_update()`, `lm3533_write()`, `lm3533_read()`, and `lm3533_ctrlbank_*()`. Attribute groups expose ALS channel/enabled state, rise/fall time, PWM, linear mode, and ID.

## Control Flow
Probe gets parent MFD data and platform data, validates the LED control-bank ID, allocates state, initializes the control-bank wrapper, registers the LED on the parent device, programs max current/PWM, and enables the control bank. Brightness zero disables any active blink pattern and sets control-bank brightness. Blink setup validates delay ranges, maps requested delays to hardware timing codes, writes pattern high/low time registers, and enables the pattern bit. Remove/shutdown disable the control bank and unregister/turn off the LED.

## Dependencies
The driver depends on the LM3533 MFD core, platform data, LED class APIs, mutexes, and sysfs attribute helpers/macros from the LM3533 headers.

## Integration Points
It registers as platform driver `lm3533-leds`, with parent MFD creating one child per low-voltage control bank. The object is built from `CONFIG_LEDS_LM3533`.

## Risks
The driver has extensive sysfs register controls, so invalid user input must be carefully bounded; rise/fall and delay values are clamped or rejected. ALS attributes are hidden only when `have_als` is false. Blink timing uses approximate hardware buckets, so returned delay values can differ from requested values.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LM3533` maps to `leds-lm3533.o`. Tests should cover platform-data validation, brightness get/set, blink delay mapping and limits, sysfs attribute validation, ALS attribute visibility, and shutdown disabling patterns.
