# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00leds.h

## Purpose
`rt2x00leds.h` defines the minimal LED metadata used by the rt2x00 LED support code and embedded in `struct rt2x00_dev`.

## Important APIs/Data Structures
`enum led_type` distinguishes radio, association, activity, and quality LEDs. `struct rt2x00_led` stores a backpointer to `struct rt2x00_dev`, a `struct led_classdev`, the logical LED type, and flags `LED_INITIALIZED` and `LED_REGISTERED`.

## Control Flow
Hardware drivers initialize `struct rt2x00_led` instances and mark them initialized. Generic LED registration checks those flags, registers LED class devices, and later toggles brightness based on type and radio/link state.

## Dependencies
The header depends on Linux LED class definitions and the forward availability of `struct rt2x00_dev` from inclusion context. It is included by `rt2x00.h`.

## Integration Points
`struct rt2x00_dev` contains radio, association, and quality/activity LED instances when LED support is enabled. `rt2x00leds.c` consumes this structure, while hardware-specific code supplies brightness callbacks.

## Risks
The quality and activity roles share `led_qual` in `struct rt2x00_dev`, so type assignment controls behavior. Missing initialization flags prevent registration silently. Incorrect brightness callbacks can make generic LED operations touch invalid hardware state.

## Test/Build Signals
Build with `CONFIG_RT2X00_LIB_LEDS`. Runtime signals include initialized LEDs becoming registered, flags changing on unregister, and type-specific helper functions affecting only matching LED types.
