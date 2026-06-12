# Research: sources/linux/drivers/leds/leds-regulator.c

## Purpose
This driver exposes a regulator-backed LED. Brightness either toggles a regulator or selects one of the regulator's supported voltages before enabling the supply.

## Important APIs/Data Structures
`struct regulator_led` contains the `led_classdev`, enabled state, mutex, and exclusive `vled` regulator handle. Helper functions derive maximum brightness from `regulator_count_voltages()` and map LED brightness to `regulator_list_voltage()`. Registration uses `led_classdev_register_ext()`.

## Control Flow
`regulator_led_probe()` obtains the exclusive `vled` regulator, allocates state, reads optional legacy platform data, determines max/default brightness, records whether the regulator is already enabled, and registers the LED. `regulator_led_brightness_set()` serializes updates, disables the regulator for `LED_OFF`, otherwise sets voltage when multiple levels are available and enables the regulator. Removal unregisters and disables the supply.

## Dependencies
The driver depends on platform devices, the regulator consumer API, LED class, optional OF matching for compatible `regulator-led`, and optional legacy `led_regulator_platform_data`.

## Integration Points
The LED core invokes the blocking brightness callback. Board files or firmware provide the `vled` supply and optional LED naming/default brightness through platform data or firmware node labels.

## Risks
Voltage selection assumes brightness level `n` maps to regulator voltage index `n - 1`. A regulator with sparse or invalid voltage tables may degrade to binary on/off. `regulator_led_enable()` logs enable failures but does not propagate them to the brightness callback. Remove always disables, even if the regulator was initially enabled by firmware or another path.

## Test/Build Signals
Build with regulator and LED class support. Runtime signals include successful exclusive `vled` acquisition, correct `max_brightness`, voltage changes across brightness steps, and regulator disable on brightness zero and driver removal.
