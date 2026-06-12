# Research: sources/linux/include/dt-bindings/leds/leds-netxbig.h

## Purpose
This header defines LaCie Netxbig LED mode constants for board-specific LED bindings.

## Important APIs/Data Structures
It exports `NETXBIG_LED_OFF`, `NETXBIG_LED_ON`, `NETXBIG_LED_SATA`, `NETXBIG_LED_TIMER1`, `NETXBIG_LED_TIMER2` for off, on, SATA activity, and two timer-driven modes.

## Control Flow
There is no executable control flow. Device-tree source includes the header, macro values are expanded by dtc, and the appropriate LED or backlight driver later parses those numeric or string property values during probe.

## Dependencies
It has no include dependencies and only provides controller mode IDs.

## Integration Points
Netxbig board DTS files use these constants in LED mode tables consumed by the platform LED driver.

## Risks
The modes are board/controller-specific and should not be treated as generic LED triggers. A wrong mode ID changes hardware blinking behavior.

## Test/Build Signals
Run dtc and `make dtbs_check` for board files that include this header. Runtime signals are LED/backlight driver probe success, expected LED class device names/functions, correct color/function metadata, and visible behavior matching off/on/blink/brightness/channel settings.
