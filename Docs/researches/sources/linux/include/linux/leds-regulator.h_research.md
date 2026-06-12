# Research: sources/linux/include/linux/leds-regulator.h

## Purpose
`leds-regulator.h` defines platform data for LEDs driven through a regulator supply.

## Important APIs/Data Structures
`struct led_regulator_platform_data` contains the LED class name and initial `enum led_brightness` value. The comments document the expected regulator supply id, `vled`, and how platform-device ids align with regulator consumer device names.

## Control Flow
There are no functions. Platform code describes a regulator-backed LED; the `leds-regulator` driver consumes the name and initial brightness during probe and uses the regulator framework to turn the LED on or off.

## Dependencies
It includes `linux/leds.h` for `enum led_brightness` and LED naming conventions. The driver side depends on the regulator framework.

## Integration Points
Legacy board files use this header to connect regulator consumer declarations to `leds-regulator` platform devices. The exposed LED then integrates with the LED class and triggers.

## Risks
The `name` pointer must remain valid long enough for driver registration. Incorrect platform-device ids or supply names prevent regulator lookup. Brightness semantics are coarse because regulators generally expose enable/disable rather than precise current control.

## Test/Build Signals
Build with the regulator LED driver and regulator framework. Runtime signals include regulator lookup by `vled`, initial brightness application, LED class registration, trigger operation, and probe failure on missing supplies.
