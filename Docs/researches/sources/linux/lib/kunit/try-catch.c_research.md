# Research: sources/linux/lib/kunit/try-catch.c

## Purpose
This file implements the KUnit try/catch execution wrapper that runs risky test code in a kernel thread and converts throws, faults, and timeouts into catch callbacks.

## Important APIs/Data Structures
- `kunit_try_catch_throw()` marks the try result as `-EFAULT` and exits the current kthread.
- `kunit_generic_run_threadfn_adapter()` invokes the try callback and normalizes untouched `-EINTR` to success.
- `kunit_try_catch_run()` creates and wakes the worker thread, waits for completion, handles timeout/error states, logs diagnostics, and invokes catch when needed.
- `struct kunit_try_catch` stores test pointer, callbacks, timeout, context, and result state.

## Control Flow
- Run setup stores context/result, creates `kunit_try_catch_thread`, takes a task reference, and wakes it.
- The parent waits on the task completion pointer with the configured timeout.
- Timeout stops the thread and sets `-ETIMEDOUT`; throw maps to `-EFAULT` and then resets result before catch; `-EINTR` is treated as fault-like diagnostic path.
- On zero result the catch callback is skipped; all nonzero terminal states call catch with the stored context.

## Dependencies
- Includes KUnit test APIs, Linux completions, kernel helpers, kthreads, scheduler task helpers, and `try-catch-impl.h`.
- Depends on kthread `vfork_done` completion behavior for observing thread exit.

## Integration Points
- Used by KUnit core case execution in `test.c` and by self-tests in `kunit-test.c`.
- Provides the fault isolation layer that lets KUnit continue after aborting assertions or controlled failures.

## Risks
- Directly using `task_struct->vfork_done` is a delicate kernel-internal dependency.
- Timeout handling calls `kthread_stop()` after wait expiry; hung or uninterruptible test code can still be problematic.
- Result codes are overloaded for throw/fault/timeout semantics, so new error paths must not collide accidentally.

## Test/Build Signals
- Build signal: KUnit core links exported try/catch symbols.
- Runtime signal: try/catch self-tests show successful try, thrown try, and fault/timeout paths dispatch expected catch behavior.
