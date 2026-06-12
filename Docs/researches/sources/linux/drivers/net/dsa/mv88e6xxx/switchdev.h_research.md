# Research: sources/linux/drivers/net/dsa/mv88e6xxx/switchdev.h

## Purpose

This header declares the mv88e6xxx switchdev integration entry point for handling ATU miss violations.

## Important APIs and Data Structures

- `mv88e6xxx_handle_miss_violation()` accepts a chip, port, ATU entry, and FID, then reports a locked FDB event through switchdev.
- The prototype depends on `struct mv88e6xxx_chip` and `struct mv88e6xxx_atu_entry` from `chip.h`.

## Control Flow

The header has no runtime control flow. It exposes the implementation in `switchdev.c` to violation handling code.

## Dependencies

It includes `chip.h` and standard include guards.

## Integration Points

ATU violation code includes this header to call the switchdev bridge notification helper.

## Risks

Any prototype drift with `switchdev.c` breaks builds. The narrow API means all policy decisions are currently concentrated in the implementation.

## Test and Build Signals

Compilation verifies declaration consistency. Runtime behavior is covered by locked FDB and switchdev notifier tests for `switchdev.c`.
