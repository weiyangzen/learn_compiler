# Research: sources/linux/include/linux/platform_data/gpio_backlight.h

## Purpose
This header defines minimal platform data for a simple GPIO-controlled backlight.

## Important APIs/data structures
- `struct gpio_backlight_platform_data` contains a single `struct device *dev` back-reference.

## Control flow
Platform setup passes the device pointer to the GPIO backlight driver. The driver uses the associated device context while controlling a backlight through a GPIO line described elsewhere.

## Dependencies
The header forward-declares `struct device` and has no other dependencies.

## Integration points
Backlight driver probe, platform-device setup, and device-managed resource/logging paths integrate through the `dev` pointer.

## Risks
The pdata does not describe the GPIO itself, so correct operation depends on additional platform resources. The device pointer lifetime must be valid for the backlight driver's use.

## Test/build signals
Build signals are simple inclusion by the GPIO backlight driver. Runtime validation should confirm probe, GPIO acquisition from companion resources, and brightness/on-off state changes.
