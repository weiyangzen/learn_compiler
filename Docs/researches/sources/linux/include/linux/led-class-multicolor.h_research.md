# Research: sources/linux/include/linux/led-class-multicolor.h

## Purpose
`led-class-multicolor.h` defines the LED multicolor class extension used for RGB and other multi-channel LED clusters presented as one logical LED.

## Important APIs/Data Structures
`struct mc_subled` describes one color component with color index, brightness, intensity, and hardware channel. `struct led_classdev_mc` embeds `struct led_classdev`, stores the number of colors, and references the sub-LED array. `lcdev_to_mccdev()` converts a base LED class device to its multicolor wrapper. Public APIs register/unregister multicolor devices and calculate component brightness with `led_mc_calc_color_components()`.

## Control Flow
A driver fills component metadata, registers through `led_classdev_multicolor_register_ext()` or a devm wrapper, and uses LED core brightness callbacks. The class helper computes per-channel brightness values from aggregate brightness and component intensities.

## Dependencies
It depends on `linux/leds.h` and LED color identifiers from `dt-bindings/leds/common.h`.

## Integration Points
RGB LED drivers, device-tree described multicolor LEDs, and LED triggers use this class to coordinate logical brightness with per-color channels. It inherits LED naming, sysfs, trigger, and lifecycle behavior from the base LED class.

## Risks
Sub-LED arrays must remain valid for the classdev lifetime. Incorrect color indices or intensity normalization can produce wrong color output. Drivers must keep hardware channel ordering consistent with `struct mc_subled`.

## Test/Build Signals
Build with multicolor LED class and RGB drivers. Runtime signals include registration, color sysfs exposure, brightness-to-component calculation, trigger behavior, and devm unregister cleanup.
