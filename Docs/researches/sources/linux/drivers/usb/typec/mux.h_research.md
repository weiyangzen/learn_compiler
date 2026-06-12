# Research: sources/linux/drivers/usb/typec/mux.h

## Purpose
`mux.h` defines the internal device wrappers for Type-C orientation switches and mode muxes registered with `mux.c`.

## Important APIs/Data Structures
- `struct typec_switch_dev` embeds `struct device` and stores a `typec_switch_set_fn_t` callback.
- `struct typec_mux_dev` embeds `struct device` and stores a `typec_mux_set_fn_t` callback.
- Conversion macros are `to_typec_switch_dev()` and `to_typec_mux_dev()`.
- Device type externs and predicates are `typec_switch_dev_type`, `typec_mux_dev_type`, `is_typec_switch_dev()`, and `is_typec_mux_dev()`.

## Control Flow
- The header has no executable logic.
- `mux.c` allocates these wrappers, device core calls their release callbacks, and hardware drivers receive them in set callbacks.

## Dependencies
- Includes public `<linux/usb/typec_mux.h>` for callback types and state structs.
- Depends on `mux.c` for device type definitions and lifetime management.

## Integration Points
- Shared between Type-C mux core and concrete mux/switch drivers.
- Provides internal type checks used when resolving fwnode graph connections.

## Risks
- Device type checks assume initialized device objects; using these macros on unrelated or partially initialized devices is unsafe.
- The wrappers intentionally expose only callback storage, so additional per-device behavior must go through driver data.

## Test/Build Signals
- Validated by compiling `mux.c` and all mux drivers.
- Runtime validation is indirect through successful registration, matching, callback dispatch, and release of switch/mux devices.
