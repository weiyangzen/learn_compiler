# Research: sources/linux/drivers/gpu/host1x/syncpt.h

## Purpose
Declares syncpoint and waitbase structures plus internal helpers for state tracking and validation.

## Important APIs/data structures
`struct host1x_syncpt_base`, `struct host1x_syncpt`, `HOST1X_SYNCPT_RESERVED`, count/init/deinit/save/restore/load functions, `host1x_syncpt_incr_max()`, validity/idle/client-managed checks, and `host1x_syncpt_set_locked()`.

## Control flow
Syncpoints hold kref-managed ownership, atomic min/max counters, optional waitbase, name, client-management flag, fence list, and lockout flag used after failed recovery.

## Dependencies
Includes atomics, public host1x definitions, krefs, scheduler primitives, fence and interrupt headers.

## Integration points
Shared by syncpoint core, CDMA timeout recovery, channel submission, interrupt/fence handling, and hardware syncpoint ops.

## Risks
Atomic read barriers and signed wrap comparisons underpin completion correctness. The `locked` flag blocks later submissions after recovery failure, so callers must check it under the right lock.

## Test/build signals
Compile signal is broad use across the host1x subsystem. Runtime signal is coherent min/max accounting in debugfs and correct wait expiration.
