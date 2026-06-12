# Research: sources/linux/drivers/dpll/zl3073x/prop.h

## Purpose
This header defines the transient pin-property bundle used during Linux DPLL pin registration and declares the property-derivation helpers.

## Important APIs/Data Structures
`struct zl3073x_pin_props` holds a firmware-node handle, embedded `struct dpll_pin_properties`, a generated package-label buffer, and an `esync_control` flag. The public APIs are `zl3073x_prop_dpll_type_get()`, `zl3073x_pin_props_get()`, and `zl3073x_pin_props_put()`.

## Control Flow
The typical flow is allocate/fill with `zl3073x_pin_props_get()`, consume the embedded `dpll_pin_properties` during pin registration, then free associated memory and references via `zl3073x_pin_props_put()`.

## Dependencies
It depends on `<linux/dpll.h>` and `core.h`, because both logical DPLL properties and current hardware context are part of the derived result.

## Integration Points
`dpll.c` is the primary consumer. The produced firmware-node handle and label data also affect later ref-sync pairing and userspace-visible pin identity.

## Risks
The embedded `dpll_pin_properties` points at memory owned by the wrapper object, so lifetime discipline matters: callers must not outlive the property bundle except by copying needed fields into long-lived structures.

## Test/Build Signals
Compile-time compatibility with `dpll.c` and runtime correctness of pin metadata are the main signals.
