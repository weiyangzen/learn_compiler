# Research: sources/linux/drivers/md/dm-vdo/thread-utils.c

## Purpose
`thread-utils.c` wraps Linux kthread creation and joining for VDO worker threads. It tracks live thread wrappers, applies VDO naming conventions, registers each worker as an allocating thread, and frees wrapper storage after completion.

## Important APIs/Data Structures
The file defines private `struct thread`, containing the target function/data, hlist linkage, task pointer, and completion. Public APIs are `vdo_initialize_threads_mutex()`, `vdo_create_thread()`, and `vdo_join_threads()`. Static globals `thread_list` and `thread_mutex` track active wrappers.

## Control Flow
`vdo_create_thread()` allocates a wrapper, stores the callback and data, initializes a completion, builds an appropriate kthread name, and starts `thread_starter()` with `kthread_run()`. `thread_starter()` records `current`, adds the wrapper to the global list, registers the thread as an allocating thread, invokes the caller function, unregisters allocation context, completes `thread_done`, and returns. `vdo_join_threads()` waits interruptibly until completion, sleeping briefly after signals, removes the wrapper from the list, and frees it.

## Dependencies
The implementation uses kernel kthreads, mutexes, completions, `fsleep()`, current task naming, and local VDO helpers from `errors.h`, `logger.h`, and `memory-alloc.h`. It also calls allocating-thread registry functions declared elsewhere.

## Integration Points
VDO subsystems use `vdo_create_thread()` for background workers that should participate in VDO memory-allocation tracking and naming conventions. Callers keep the returned opaque `struct thread *` and later pass it to `vdo_join_threads()`.

## Risks
`thread_list` is declared but not explicitly initialized in this file; it relies on zero/static initialization being a valid empty hlist head. The worker function has no direct stop flag in this wrapper, so the caller's function must return before join can complete. `vdo_join_threads()` ignores interrupts except for a short sleep and continues waiting. Failure after wrapper allocation must free memory, which the current code does on `kthread_run()` error.

## Test/Build Signals
Tests should cover successful creation/join, kthread naming with and without colon prefixes, allocation failure, `kthread_run()` failure, and signal interruption during join. Build coverage must ensure allocating-thread registry declarations are visible through included headers.
