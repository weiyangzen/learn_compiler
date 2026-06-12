# Research: sources/linux/include/linux/timer_types.h

## Purpose
Defines the storage layout for the kernel jiffies-based timer object.

## Important APIs/Data Structures
`struct timer_list` stores an hlist entry, expiry jiffies, callback function pointer, flags, and optional lockdep map. Runtime-mutated fields are grouped for cache locality.

## Control Flow
This header has no executable control flow. `timer.h` and timer wheel implementation code initialize, queue, mutate, and execute `struct timer_list` instances.

## Dependencies
The header includes lockdep type declarations and kernel integer types.

## Integration Points
Timer users embed `struct timer_list` in subsystem objects and initialize it through `timer.h` macros and functions.

## Risks
The structure layout is core-kernel sensitive. Direct field manipulation outside timer APIs can break locking, debugobjects, or timer wheel invariants.

## Test/Build Signals
Compile timer users with and without `CONFIG_LOCKDEP`. Runtime coverage comes from timer API tests rather than this header alone.
