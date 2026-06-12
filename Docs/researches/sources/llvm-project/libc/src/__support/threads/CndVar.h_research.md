# Research: sources/llvm-project/libc/src/__support/threads/CndVar.h

## Purpose
Implements a platform-independent condition variable abstraction over libc futex and mutex primitives, supporting process-private FIFO wakeup and a simpler process-shared path.

## Important APIs/Data Structures
`CndVarResult` reports success, mutex error, or timeout. `CndVar` contains private `CancellationBarrier`, intrusive `QueueNode`, stack-allocated `CndWaiter`, a waiter queue or shared waiter counter, and a queue lock or shared futex.

## Control Flow
For private condition variables, waiters enqueue a stack node, unlock the user mutex, block on a per-waiter `RawMutex`, then reacquire the user mutex and pass wakeup to the next queued waiter. Notification marks queued waiters as signalled, handles cancellation races through `CancellationBarrier`, separates the propagation queue, and wakes the first waiter. For shared condition variables, a sequence futex and waiter count are used instead.

## Dependencies
Depends on atomics, `Mutex`, `RawMutex`, platform `Futex`, `sleep_briefly`, `AbsTimeout`, and optionally monotonic timeout conversion.

## Integration Points
Used by pthread condition variables and by the Linux barrier implementation. It also reaches into `Mutex` raw futex state for requeue optimization when the mutex can be requeued.

## Risks
Major risks are cancellation races, timeout races after signal consumption, FIFO propagation correctness, futex requeue portability, process-shared semantics, and maintaining the small size assumptions required by barrier storage.

## Test/Build Signals
Tests should cover notify-one, broadcast, timeout, private versus shared mode, FIFO-ish wake ordering, destroyed/reset state, mutex relock errors, and futex requeue fallback behavior.
