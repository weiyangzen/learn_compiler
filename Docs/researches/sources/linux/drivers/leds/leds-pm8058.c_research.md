# Research: sources/linux/drivers/leds/leds-pm8058.c

## Purpose
This file implements LED class support for Qualcomm PM8058 common, keypad, and flash LEDs. It controls brightness by updating bitfields in a parent PMIC regmap register specified by device tree.

## Important APIs/Data Structures
`struct pm8058_led` stores the parent regmap, register offset, LED type, and LED class device. `pm8058_led_set()` maps brightness to either a 5-bit common LED field or 4-bit keypad/flash field. `pm8058_led_get()` reads back the same field. Probe selects LED type from OF match data and applies default state.

## Control Flow
Probe gets match data, obtains the parent regmap, reads the `reg` property, configures brightness callbacks and max brightness, applies `default-state` as on/keep/off, sets suspend/resume flags for keypad/flash LEDs, and registers the LED with fwnode-backed naming. Brightness operations update the appropriate mask/shift field; brightness_get returns the decoded field or off on read errors.

## Dependencies
The driver depends on a parent regmap, platform devices, OF match data, LED class extended registration, and PM8058 register layout knowledge.

## Integration Points
DT compatibles select LED type: `"qcom,pm8058-led"`, `"qcom,pm8058-keypad-led"`, and `"qcom,pm8058-flash-led"`. The child node's `reg` property identifies the PMIC register. User space receives standard LED class brightness and brightness_get behavior.

## Risks
Brightness_set returns void, so regmap write failures only log errors. The driver does not validate that the `reg` offset matches the selected LED type. For unknown type values, brightness operations effectively become no-ops/off, but match data should prevent that.

## Test/Build Signals
Build signals include platform OF and regmap support. Runtime signals include successful parent regmap lookup, valid `reg` parsing, default-state application, LED class registration, and correct max brightness of 31 for common or 15 for keypad/flash types.
