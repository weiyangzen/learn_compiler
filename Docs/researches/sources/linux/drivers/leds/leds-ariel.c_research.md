# Research: sources/linux/drivers/leds/leds-ariel.c

## Purpose
This platform driver controls Dell Wyse 3020 status LEDs through an embedded-controller RAM regmap. It exposes blue, amber, and green LEDs with brightness and blink control.

## Important APIs/Data Structures
`enum ec_index` names EC RAM slots for the three LEDs. `struct ariel_led` stores the EC regmap, EC index, and `led_classdev`. The helper macro converts from classdev to driver state.

## Control Flow
Probe obtains the parent `ec_ram` regmap, allocates three LED descriptors, assigns EC indices and names, installs brightness get/set and blink callbacks, and registers all three with devres. Brightness get reads the EC status and maps `EC_LED_OFF` to `LED_OFF`, anything else to `LED_FULL`. Brightness set writes off or steady state. Blink set chooses off, steady, or blink EC codes based on requested delays, defaulting to blink when both delays are nonzero.

## Dependencies
It depends on a parent platform device exposing an `ec_ram` regmap, the LED class, platform bus, and regmap read/write helpers.

## Integration Points
The platform driver binds under the EC provider and creates normal LED class entries for board status indicators. LED triggers can drive hardware blink through `blink_set`.

## Risks
The blink API collapses arbitrary delays to a single EC blink mode, so user-requested timing is not precise. Failed EC reads report off, which can hide transient regmap errors from user space.

## Test/Build Signals
Build with platform/regmap/LED class support is required. Runtime signals are parent regmap discovery, registration of all three LEDs, correct EC writes for off/steady/blink, and stable behavior when triggers request default blink delays.
