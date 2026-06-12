# Research: sources/linux/tools/testing/memblock/linux/mutex.h

## Purpose
Provides minimal mutex macros for user-space memblock simulator compilation.

## Important APIs/data structures
Defines `DEFINE_MUTEX(name)` as an `int`, `dummy_mutex_guard()`, and `guard(mutex)` as a macro resolving to the dummy guard helper naming pattern.

## Control flow
There is no locking behavior; the dummy guard function does nothing.

## Dependencies
No external dependencies beyond C syntax and include guards.

## Integration points
Satisfies kernel mutex declarations and guard-style usage in code included by the simulator.

## Risks
No mutual exclusion is modeled. This is acceptable for single-threaded simulator tests but invalid for concurrency behavior.

## Test/build signals
Successful memblock simulator compilation is the signal; there are no locking-specific tests here.
