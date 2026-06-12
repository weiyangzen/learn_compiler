# Research: sources/linux/include/dt-bindings/leds/leds-pca955x.h

## Purpose
This header defines PCA955x output-type constants for LED controller device-tree nodes.

## Important APIs/Data Structures
It exports `PCA955X_TYPE_NONE`, `PCA955X_TYPE_LED`, `PCA955X_TYPE_GPIO` for unused, LED, and GPIO output roles.

## Control Flow
There is no executable control flow. Device-tree source includes the header, macro values are expanded by dtc, and the appropriate LED or backlight driver later parses those numeric or string property values during probe.

## Dependencies
It has no include dependencies.

## Integration Points
PCA955x DTS nodes use these constants to classify expander outputs for the LED/GPIO driver.

## Risks
Output classification is part of the board description; misclassification can expose a hardware LED as a GPIO or leave it unused.

## Test/Build Signals
Run dtc and `make dtbs_check` for board files that include this header. Runtime signals are LED/backlight driver probe success, expected LED class device names/functions, correct color/function metadata, and visible behavior matching off/on/blink/brightness/channel settings.
