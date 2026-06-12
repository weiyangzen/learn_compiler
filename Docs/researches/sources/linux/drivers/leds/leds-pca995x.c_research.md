# Research: sources/linux/drivers/leds/leds-pca995x.c

## Purpose
This file implements LED brightness support for PCA9952, PCA9955B, and PCA9956B I2C LED drivers. It registers fwnode-described outputs and controls each output via LEDOUT selector bits and per-output PWM registers.

## Important APIs/Data Structures
`struct pca995x_chipdef` defines number of LEDs, PWM register base, and the global current register. `struct pca995x_chip` holds regmap, static LED array, and chip definition. `struct pca995x_led` stores output number, LED class device, and parent chip. `pca995x_brightness_set()` maps off/full/intermediate brightness to LEDOUT selector states and PWM writes.

## Control Flow
Probe requires a firmware node, allocates chip state, initializes an 8-bit regmap, parses child nodes by `reg`, rejects duplicates/out-of-range outputs, stores fwnode references, registers LED class devices for populated outputs, writes MODE1 normal-mode configuration, and sets all-output current (`IREFALL`) to half scale. Brightness changes write PWM first for intermediate values and then route the LED to PWM mode; full and off update only selector bits.

## Dependencies
The driver depends on I2C, regmap, firmware-node child parsing, LED class extended registration, and OF/I2C match data for chip definitions.

## Integration Points
DT compatibles select chip definitions for 16- or 24-output variants. Child nodes define output indices through `reg` and provide LED naming via standard LED bindings. User space gets per-output LED class devices with 0-255 brightness.

## Risks
Child `reg` validation compares against `PCA995X_MAX_OUTPUTS` rather than the selected chip's `num_leds`, so a 16-output chip may accept child nodes above its real output count. Fwnode handles acquired during successful registration are not explicitly put after registration, relying on lifetime assumptions. There is no brightness_get or blink support.

## Test/Build Signals
Build signals include regmap and OF/I2C match compilation. Runtime signals include successful LED registration for child nodes, MODE1 write to normal mode, IREFALL half-current write, and correct LEDOUT/PWM register changes on off/full/intermediate brightness.
