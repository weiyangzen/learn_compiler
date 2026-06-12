# Research: sources/llvm-project/libc/src/__support/threads/linux/barrier.cpp

## Purpose
Implements the internal Linux pthread barrier abstraction using two condition variables and one mutex.

## Important APIs/Data Structures
Implements `Barrier::init`, `Barrier::wait`, and `Barrier::destroy`. The object tracks `expected`, `waiting`, `blocking`, `entering`, `exiting`, and `m`.

## Control Flow
Initialization validates nonzero count and placement-news condition variables and mutex. `wait()` blocks entrants while a previous generation exits, increments the waiting count, broadcasts `exiting` when the last expected thread arrives, decrements on exit, and the last exiting thread resets `blocking`, broadcasts `entering`, and returns `PTHREAD_BARRIER_SERIAL_THREAD`.

## Dependencies
Depends on errno macros, placement new, `CndVar`, and `Mutex`.

## Integration Points
Backs pthread barrier APIs on Linux and depends on internal condition variable semantics.

## Risks
Barrier attributes are asserted null with a TODO, although `attr->pshared` is referenced in placement new expressions. Destroy does not check active waiters beyond resetting contained primitives.

## Test/Build Signals
Tests should cover count zero rejection, serial-thread return uniqueness, reuse across generations, concurrent entrants during draining, and process-shared attribute behavior once implemented.
