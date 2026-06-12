# Research: sources/linux/drivers/leds/leds-da9052.c

## Purpose
`leds-da9052.c` drives the LED-capable GPIO outputs of Dialog DA9052 PMICs using platform data.

## Important APIs/Data Structures
`struct da9052_led` embeds a LED class device, DA9052 MFD pointer, LED register index, and ID. `led_reg[]` maps the two supported LEDs to DA9052 LED control registers. `da9052_set_led_brightness()` writes brightness plus the dim bit.

## Control Flow
Probe gets parent DA9052 and platform data, allocates an array sized by `pled->num_leds`, registers each LED, initializes it to off, and configures GPIO 14/15 as high-level open-drain outputs. Brightness writes go directly to the selected LED control register. Remove turns each LED off and unregisters it.

## Dependencies
The driver depends on DA9052 MFD register access helpers, DA9052 platform data, LED platform data, and platform-device probing.

## Integration Points
It registers as platform driver `da9052-leds`, using parent MFD driver data and platform LED definitions. The object is built from `CONFIG_LEDS_DA9052`.

## Risks
Probe depends entirely on platform data and assumes `pled->leds[i].flags` is a valid index into the two-register `led_reg[]` array. GPIO configuration happens after class device registration, so partial failures must unwind registered LEDs. Initialization errors after LED registration continue for individual LEDs but later GPIO configuration failure unwinds.

## Test/Build Signals
Build signal: `CONFIG_LEDS_DA9052` maps to `leds-da9052.o`. Tests should verify missing platform-data failures, two-LED registration, brightness register writes, GPIO 14/15 configuration, and error-path unregister loops.
