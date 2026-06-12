# Research: sources/linux/include/dt-bindings/leds/leds-lp55xx.h

## Purpose
This header defines LP55xx LED charge-pump mode constants for device-tree configuration.

## Important APIs/Data Structures
It exports `LP55XX_CP_OFF`, `LP55XX_CP_BYPASS`, `LP55XX_CP_BOOST`, `LP55XX_CP_AUTO` to select off, bypass, boost, or automatic charge-pump behavior.

## Control Flow
There is no executable control flow. Device-tree source includes the header, macro values are expanded by dtc, and the appropriate LED or backlight driver later parses those numeric or string property values during probe.

## Dependencies
It has no include dependencies and is consumed by LP55xx LED controller bindings and drivers.

## Integration Points
LP55xx DTS nodes use these values for charge-pump mode properties that the driver converts into chip register settings.

## Risks
Selecting an inappropriate charge-pump mode can reduce LED current headroom or waste power; the numeric values must match what the LP55xx driver expects.

## Test/Build Signals
Run dtc and `make dtbs_check` for board files that include this header. Runtime signals are LED/backlight driver probe success, expected LED class device names/functions, correct color/function metadata, and visible behavior matching off/on/blink/brightness/channel settings.
