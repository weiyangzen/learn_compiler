# Research: sources/linux/drivers/leds/leds-da903x.c

## Purpose
`leds-da903x.c` is a platform-data LED driver for Dialog DA9030/DA9034 PMIC LED and vibrator outputs.

## Important APIs/Data Structures
`struct da903x_led` embeds `struct led_classdev`, the parent MFD device, LED ID, and platform flags. `da903x_led_set()` maps LED class brightness into DA9030 or DA9034 register encodings and writes through `da903x_write()`.

## Control Flow
Probe reads `struct led_info` platform data, validates the platform ID against DA9030/DA9034 LED/vibrator ranges, allocates one LED object, copies name/default trigger/flags, and registers the class device on the PMIC parent. Brightness changes switch on the ID and write the matching control register, including DA9030 inverted PWM encoding, DA9030/DA9034 vibrator handling, and DA9034 ramp flag support. Remove unregisters the LED.

## Dependencies
The file depends on the DA903x MFD API, platform device IDs, platform LED info, and the LED class framework.

## Integration Points
This is a child platform driver named `da903x-led`; the MFD creates devices with IDs identifying individual outputs. The local Makefile builds it from `CONFIG_LEDS_DA903X`.

## Risks
There is no Device Tree parsing and no devm LED registration, so cleanup relies on explicit remove/error paths. Brightness scaling and bit layout differ by chip family and ID; incorrect platform IDs or flags can drive the wrong register semantics.

## Test/Build Signals
Build signal: `CONFIG_LEDS_DA903X` maps to `leds-da903x.o`. Tests should instantiate valid and invalid IDs, verify register writes for DA9030 LEDs/vibrator and DA9034 LEDs/vibrator, and confirm unregister on remove.
