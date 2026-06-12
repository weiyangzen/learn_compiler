# Research: sources/linux/include/linux/mfd/wm831x/gpio.h

## Purpose
This header defines WM831x GPIO control register bitfields and pull configuration constants for GPIO child drivers.

## Important APIs/data structures
The macros describe a repeated GPIOx control register layout for direction, pull selection, interrupt mode, power domain, polarity, open-drain, enable/tri-state, and function selection. Convenience constants encode no-pull, pull-down, and pull-up values shifted into the pull field.

## Control flow
There are no functions. Runtime GPIO control consists of reading or writing each GPIOx control register through the WM831x core register APIs, preserving unrelated mode bits while changing direction, pull, function, or output behavior.

## Dependencies
The header is self-contained in content but expects kernel integer and bit definitions to be available through includers. It is normally used with `wm831x/core.h`.

## Integration points
The WM831x GPIO driver, IRQ logic, and platform data mapping integrate through these field masks. Core state in `struct wm831x` also caches GPIO level/update information for related interrupt controller behavior.

## Risks
`WM831X_GPN_ENA` and `WM831X_GPN_TRI` share bit 7 with different semantic names, so callers must choose the correct interpretation for the chip mode. Function selection can repurpose pins away from GPIO.

## Test/build signals
Build signals include GPIO driver compilation with these macros. Runtime signals include correct direction changes, pull configuration, interrupt polarity/mode behavior, open-drain operation, and preservation of alternate-function settings.
