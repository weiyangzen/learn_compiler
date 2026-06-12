# Research: sources/linux/include/linux/gpio/property.h

## Purpose
This header provides a software-node property helper for describing GPIO references through the generic property API.

## Important APIs/Data Structures
`PROPERTY_ENTRY_GPIO()` wraps `PROPERTY_ENTRY_REF()` to encode a GPIO property as a reference to a chip software node, an index, and flags. `swnode_gpio_undefined` is an extern sentinel software node for undefined GPIO references.

## Control Flow
Code constructing software-node property arrays uses `PROPERTY_ENTRY_GPIO()` to describe GPIO dependencies. The property subsystem then presents those references to GPIO lookup code as firmware-style properties.

## Dependencies
The file depends on `<linux/property.h>` and forward-declares `struct software_node`.

## Integration Points
Platform code that creates software nodes can use this to feed GPIO consumers that expect firmware properties, avoiding separate machine lookup tables in some cases.

## Risks
The macro is only a typed wrapper over reference properties, so correctness depends on the referenced chip node, index, and flags matching the GPIO provider. Undefined sentinel usage must be interpreted consistently by consumers.

## Test/Build Signals
Build signals are property API availability and users that compile software-node GPIO properties. Runtime signals include successful GPIO property resolution and correct failure behavior for `swnode_gpio_undefined`.
