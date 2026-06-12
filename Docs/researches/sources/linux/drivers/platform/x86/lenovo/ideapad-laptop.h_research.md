# Research: sources/linux/drivers/platform/x86/lenovo/ideapad-laptop.h

## Purpose
This header declares the notifier interface exported by the Lenovo IdeaPad laptop driver for related Lenovo modules.

## Important APIs/data structures
`enum ideapad_laptop_notifier_actions` currently defines `IDEAPAD_LAPTOP_YMC_EVENT`. The exported functions are `ideapad_laptop_register_notifier()`, `ideapad_laptop_unregister_notifier()`, and `ideapad_laptop_call_notifier()`.

## Control flow
No implementation is present in the header. Callers register a `struct notifier_block`; the implementation in `ideapad-laptop.c` invokes the blocking notifier chain for events such as YMC-related changes.

## Dependencies
The header depends only on `linux/notifier.h`.

## Integration points
It is the public local contract between `ideapad-laptop.c` and Lenovo YMC-style consumers that need to react to IdeaPad events without directly depending on the driver's internal state.

## Risks
The enum has a single action, so future extensions must preserve numeric compatibility. Consumers must be prepared for notifier calls only when the IdeaPad driver is loaded and has relevant events.

## Test/build signals
Build validation is successful compilation of notifier consumers and exported namespace linkage from `ideapad-laptop.c`.
