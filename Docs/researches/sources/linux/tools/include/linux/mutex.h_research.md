# Research: sources/linux/tools/include/linux/mutex.h

## Purpose
Empty compatibility header for mutex includes in tools builds.

## Important APIs/data structures
No mutex types or functions are defined locally.

## Control flow
Only include guards.

## Dependencies
None.

## Integration points
Satisfies includes where actual locking primitives are supplied elsewhere or unused.

## Risks
Code expecting `struct mutex` or mutex operations will not compile from this header alone.

## Test/build signals
Compile-only include resolution.
