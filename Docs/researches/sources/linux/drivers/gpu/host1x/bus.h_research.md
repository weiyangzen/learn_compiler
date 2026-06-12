# Research: sources/linux/drivers/gpu/host1x/bus.h

## Purpose
Declares the internal host1x bus type and controller registration APIs.

## Important APIs/Data Structures
The header forward declares `struct bus_type` and `struct host1x`, exposes `host1x_bus_type`, and declares `host1x_register()` plus `host1x_unregister()`.

## Control Flow
There is no executable flow. Physical host1x device code calls register/unregister to attach or detach a controller from the bus infrastructure.

## Dependencies
The header has only forward declarations and no heavy includes, keeping bus integration lightweight for host1x internals.

## Integration Points
`bus.c` defines the symbols declared here, while host1x device code uses them to publish a controller and trigger logical device/client matching.

## Risks
The APIs assume the passed `struct host1x` has initialized device, list, lock, and debugfs fields expected by `bus.c`. Misordered controller lifetime would affect all registered logical drivers.

## Test/Build Signals
Compile-time validation catches declaration/definition drift. Runtime validation is successful host1x controller registration and unregister cleanup.
