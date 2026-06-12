# Research: sources/linux/drivers/gpio/gpio-twl6040.c

## Purpose
This driver exposes output-only GPO pins on the TWL6040/TWL6041 audio companion chip through the parent MFD.

## Important APIs/Data Structures
The file uses a static `struct gpio_chip twl6040gpo_chip`. GPIO callbacks are `twl6040gpo_get()`, `twl6040gpo_set()`, `twl6040gpo_get_direction()`, and output direction. The parent `struct twl6040` is used as gpiochip data.

## Control Flow
Probe inherits the parent firmware node, gets the parent TWL6040 object, sets dynamic base, chooses `ngpio` by revision (`3` for TWL6040, `1` for TWL6041 ES2.0 or later), assigns the parent device, and registers the gpiochip. Get and set read/modify/write `TWL6040_REG_GPOCTL`; direction is always output.

## Dependencies
It depends on the TWL6040 MFD API, platform child devices, OF node inheritance, and gpiolib.

## Integration Points
The platform alias is `twl6040-gpo`. Consumers receive sleepable output-only GPIOs for audio companion GPO pins.

## Risks
The gpiochip object is static and mutated at probe time; multiple instances would share mutable fields. There is no explicit direction_input callback, so consumers must honor output-only direction. Revision-dependent GPIO count must match the parent revision helper.

## Test/Build Signals
Build requires `linux/mfd/twl6040.h`. Runtime validation should cover revision-dependent line count, read/write of `GPOCTL`, output-only direction reporting, and MFD child instantiation.
