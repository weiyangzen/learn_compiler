# Research: sources/linux/include/linux/call_once.h

## Purpose
Defines a small synchronization primitive that runs an initialization callback exactly once after it succeeds.

## Important APIs/Data Structures
State constants are `ONCE_NOT_STARTED`, `ONCE_RUNNING`, and `ONCE_COMPLETED`. `struct once` contains an atomic state and mutex. `once_init()` initializes the object with a lock class, and `call_once()` executes the callback.

## Control Flow
`call_once()` first checks for completion with acquire ordering. If not complete, it takes the mutex, rejects unexpected running state, marks running, invokes the callback, resets to not-started on negative return, or stores completed with release ordering on success.

## Dependencies
Includes types and mutex headers and uses atomic operations, lock guards, and warning helpers.

## Integration Points
Useful for lazy initialization paths where retries should be allowed after failures but successful initialization must not repeat.

## Risks
Callbacks run under the mutex and must avoid deadlocks with code that calls `call_once()` on the same object. Negative returns intentionally permit retry.

## Test/Build Signals
Tests should cover concurrent callers, successful single execution, retry after failure, and memory visibility of initialized data after completion.
