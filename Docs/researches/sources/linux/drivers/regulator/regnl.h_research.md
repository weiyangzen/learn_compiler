# Research: sources/linux/drivers/regulator/regnl.h

## Purpose

This header declares the regulator netlink event helper used to emit regulator events by regulator name and event bitmask/value.

## Important APIs/data structures

- Include guard `__REGULATOR_EVENT_H` prevents multiple inclusion.
- `int reg_generate_netlink_event(const char *reg_name, u64 event);` is the only exported declaration in this header.

## Control flow

The header has no runtime control flow. It provides a function prototype for C files that generate regulator netlink notifications.

## Dependencies

The prototype uses `u64`, so including translation units must already have Linux integer type definitions available before or through surrounding includes. No other headers are included here.

## Integration points

Regulator code that needs to notify userspace can include this header and call `reg_generate_netlink_event()` with a regulator name and event value. The implementation is expected elsewhere in the regulator subsystem.

## Risks

Because the header does not include a type header for `u64`, include ordering matters. The API also accepts a raw regulator name pointer, so callers and the implementation must agree on lifetime and null handling.

## Test/build signals

Build validation should compile every user of this header with strict include dependencies. Link validation should ensure exactly one implementation of `reg_generate_netlink_event()` is available when any caller references it. Runtime testing belongs to the implementation and callers, not this declaration-only header.
