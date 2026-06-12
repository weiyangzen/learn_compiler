# Research: sources/linux/include/dt-bindings/leds/common.h

## Purpose
This header centralizes common LED device-tree binding constants for trigger type, boost mode, standardized colors, and standardized LED function strings.

## Important APIs/Data Structures
It exports 73 macros. Numeric groups include `LEDS_TRIG_TYPE_*`, `LEDS_BOOST_*`, and `LED_COLOR_ID_*`; string-valued groups include many `LED_FUNCTION_*` names such as keyboard, power, charging, status, network, storage, and wireless functions.

## Control Flow
There is no executable control flow. Device-tree source includes the header, macro values are expanded by dtc, and the appropriate LED or backlight driver later parses those numeric or string property values during probe.

## Dependencies
It has no include dependencies and is intended to be shared by many LED controller bindings.

## Integration Points
LED DTS nodes use these constants in properties such as color, function, trigger configuration, and controller-specific boost settings; LED class drivers translate them into Linux LED class metadata and naming.

## Risks
Function macros are string ABI used for stable LED naming. Inventing near-duplicate names instead of using this header fragments userspace-visible LED names.

## Test/Build Signals
Run dtc and `make dtbs_check` for board files that include this header. Runtime signals are LED/backlight driver probe success, expected LED class device names/functions, correct color/function metadata, and visible behavior matching off/on/blink/brightness/channel settings.
