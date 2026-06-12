# Research: sources/linux/include/linux/pvclock_gtod.h

## Purpose
Declares notifier registration for paravirtual clock updates when system time changes.

## Important APIs/Data Structures
APIs are `pvclock_gtod_register_notifier()` and `pvclock_gtod_unregister_notifier()`, both operating on `struct notifier_block`.

## Control Flow
Consumers register a notifier that is invoked when system time updates; the action argument indicates whether time was stepped.

## Dependencies
Includes `linux/notifier.h`.

## Integration Points
Paravirtual timekeeping and guest clock synchronization code use this notification path.

## Risks
Notifier callbacks must handle timekeeping context correctly and unregister before their storage disappears.

## Test/Build Signals
Build coverage from pvclock users and runtime tests that step system time while registered notifiers observe updates are useful.
