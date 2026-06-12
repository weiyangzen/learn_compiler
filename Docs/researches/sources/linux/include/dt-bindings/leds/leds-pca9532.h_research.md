# Research: sources/linux/include/dt-bindings/leds/leds-pca9532.h

## Purpose
This header defines PCA9532 LED controller output-type constants and a timer selector used in device trees.

## Important APIs/Data Structures
It exports `PCA9532_TYPE_NONE`, `PCA9532_TYPE_LED`, `PCA9532_TYPE_N2100_BEEP`, `PCA9532_TYPE_GPIO`, `PCA9532_LED_TIMER2` for unused outputs, LED outputs, the Thecus N2100 beep function, GPIO outputs, and LED timer 2.

## Control Flow
There is no executable control flow. Device-tree source includes the header, macro values are expanded by dtc, and the appropriate LED or backlight driver later parses those numeric or string property values during probe.

## Dependencies
It has no include dependencies.

## Integration Points
PCA9532 DTS nodes use these values to describe how each output pin should be registered by the LED/GPIO driver.

## Risks
Pin type values influence whether the kernel exposes a pin as an LED, GPIO, or special function. Wrong values alter userspace ABI and board behavior.

## Test/Build Signals
Run dtc and `make dtbs_check` for board files that include this header. Runtime signals are LED/backlight driver probe success, expected LED class device names/functions, correct color/function metadata, and visible behavior matching off/on/blink/brightness/channel settings.
