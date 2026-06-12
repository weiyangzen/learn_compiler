# Research: sources/linux/include/dt-bindings/leds/leds-ns2.h

## Purpose
This header defines Network Space v2 LED mode constants for device-tree LED descriptions.

## Important APIs/Data Structures
It exports `NS_V2_LED_OFF`, `NS_V2_LED_ON`, `NS_V2_LED_SATA` for off, on, and SATA activity modes.

## Control Flow
There is no executable control flow. Device-tree source includes the header, macro values are expanded by dtc, and the appropriate LED or backlight driver later parses those numeric or string property values during probe.

## Dependencies
It has no include dependencies.

## Integration Points
NS2 board DTS files use these constants in LED mode declarations consumed by the corresponding platform LED driver.

## Risks
The SATA mode is a hardware/board mode, not the generic Linux disk trigger. Confusing them can produce unexpected activity indication.

## Test/Build Signals
Run dtc and `make dtbs_check` for board files that include this header. Runtime signals are LED/backlight driver probe success, expected LED class device names/functions, correct color/function metadata, and visible behavior matching off/on/blink/brightness/channel settings.
