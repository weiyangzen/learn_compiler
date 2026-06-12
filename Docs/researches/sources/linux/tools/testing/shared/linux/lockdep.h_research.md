# Research: sources/linux/tools/testing/shared/linux/lockdep.h

## Purpose
Stubs lock dependency tracking APIs for userspace shared tests.

## Important APIs/Data Structures
Defines `_LINUX_LOCKDEP_H`, `struct lock_class_key`, and no-op `lockdep_set_class()` while including `linux/spinlock.h`.

## Control Flow
Code can create lock classes and call lockdep annotation helpers without runtime tracking.

## Dependencies
Depends on the local spinlock shim.

## Integration Points
Allows kernel locking annotations to compile in userspace test objects.

## Risks
Deadlock and lock-order validation are not exercised.

## Test/Build Signals
Compilation of lockdep-annotated code validates API coverage.
