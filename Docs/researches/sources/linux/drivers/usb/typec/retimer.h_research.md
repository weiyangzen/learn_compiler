# Research: sources/linux/drivers/usb/typec/retimer.h

## Purpose
This internal header defines the private representation and type checks for Type-C retimer class devices.

## Important APIs/Data Structures
- `struct typec_retimer` embeds a `struct device` and stores the provider `set` callback.
- `to_typec_retimer()` converts a class device to its retimer object.
- `typec_retimer_dev_type` is declared for device-type assignment and matching.
- `is_typec_retimer()` checks whether a device is a Type-C retimer device.

## Control Flow
There is no runtime control flow here; the header provides helpers used by `retimer.c` during registration, lookup, and release.

## Dependencies
It includes the public `linux/usb/typec_retimer.h` header for callback and descriptor types.

## Integration Points
`retimer.c` uses this header to expose retimer devices through the retimer class while keeping the concrete object layout private to the Type-C core.

## Risks
The `is_typec_retimer()` macro is a strict device-type pointer comparison, so any retimer registration path must assign `typec_retimer_dev_type` exactly. Structure layout changes must preserve `container_of()` assumptions.

## Test/Build Signals
Compilation of `retimer.c` is the primary signal. Lookup tests should confirm only devices with `typec_retimer_dev_type` are matched.
