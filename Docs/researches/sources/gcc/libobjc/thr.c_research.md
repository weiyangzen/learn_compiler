# Research: sources/gcc/libobjc/thr.c

## Purpose
This file implements the frontend Objective-C threading API on top of GCC’s `gthr` backend. It provides thread startup for selector dispatch, runtime thread accounting, recursive mutex behavior, condition variables, and thread-local storage wrappers.

## Important APIs/Data Structures
- Global state:
  - `int __objc_thread_exit_status`
  - `int __objc_is_multi_threaded`
  - `objc_thread_callback _objc_became_multi_threaded`
- Detached-thread startup structure:
  - `struct __objc_thread_start_state { SEL selector; id object; id argument; }`
- Public APIs:
  - `objc_set_thread_callback`
  - `__objc_init_thread_system`
  - `objc_thread_detach`
  - `objc_thread_set_priority`
  - `objc_thread_get_priority`
  - `objc_thread_yield`
  - `objc_thread_exit`
  - `objc_thread_id`
  - `objc_thread_set_data`
  - `objc_thread_get_data`
  - `objc_mutex_allocate`
  - `objc_mutex_deallocate`
  - `objc_mutex_lock`
  - `objc_mutex_trylock`
  - `objc_mutex_unlock`
  - `objc_condition_allocate`
  - `objc_condition_deallocate`
  - `objc_condition_wait`
  - `objc_condition_broadcast`
  - `objc_condition_signal`
  - `objc_thread_add`
  - `objc_thread_remove`
- Private startup trampoline:
  - `__objc_thread_detach_function`

## Control Flow
- `objc_set_thread_callback` swaps the one-time “became multithreaded” hook and returns the previous callback.
- `__objc_init_thread_system` delegates directly to `__gthread_objc_init_thread_system`.
- Detached-thread path:
  - `objc_thread_detach` allocates a start-state block, fills selector/object/argument, locks `__objc_runtime_mutex`, asks the backend to spawn the thread, increments `__objc_runtime_threads_alive`, then unlocks.
  - The new thread begins in `__objc_thread_detach_function`, which frees the start state, clears TLS, marks the runtime multithreaded and triggers the callback once, looks up the selector IMP with `objc_msg_lookup`, invokes it, and exits the thread.
- Thread lifecycle wrappers mostly delegate directly to `__gthread_objc_*`.
- `objc_thread_exit` decrements `__objc_runtime_threads_alive` under the runtime lock before delegating to backend exit.
- Recursive mutex behavior:
  - allocation asks the backend to initialize `backend`, then zeros `owner` and `depth`
  - lock/trylock recognize re-entry by comparing current thread ID to `mutex->owner`
  - unlock decrements depth or fully unlocks through the backend when depth reaches zero
  - deallocate implicitly locks first, then destroys backend state and frees the wrapper
- Condition variables:
  - allocate/deallocate wrap backend create/destroy
  - `objc_condition_wait` requires ownership and depth exactly 1, clears logical ownership, waits in backend, then restores ownership/depth
  - signal/broadcast are thin backend wrappers
- External-thread integration:
  - `objc_thread_add` and `objc_thread_remove` adjust `__objc_runtime_threads_alive` under the runtime lock without invoking the multithreaded callback.

## Dependencies
- Includes:
  - public runtime headers `objc/thr.h`, `objc/message.h`, `objc/runtime.h`
  - private runtime/error headers
  - GCC config headers `config.h`, `tconfig.h`, `coretypes.h`, `tm.h`, `defaults.h`
  - `<gthr.h>` backend interface
  - `<stdlib.h>`
- Depends on `__objc_runtime_mutex` and `__objc_runtime_threads_alive` from private runtime state.
- Depends on message lookup from `sendmsg.c` for detached thread startup.

## Integration Points
- All other runtime subsystems use the mutex and thread-counting facilities here.
- GNUstep/Base-like libraries can install the multithreading callback for notifications.
- Foreign threads must call `objc_thread_add`/`objc_thread_remove` before using Objective-C APIs to keep deferred-free logic and runtime locking assumptions coherent.

## Risks
- Correctness of `sarray` deferred frees depends on accurate thread-count updates here.
- The detached-thread trampoline aborts on bad selector/state instead of reporting a recoverable failure.
- Recursive mutex semantics are implemented in frontend bookkeeping plus backend locks; inconsistency between the two layers would be subtle.
- `objc_condition_wait` requires `depth == 1`; callers using recursively held locks will fail.

## Test/Build Signals
- Backend coupling through `__gthread_objc_*` means portability tests should cover multiple gthread implementations.
- High-value tests:
  - detached selector invocation
  - one-time multi-thread callback firing
  - recursive mutex lock/unlock depth behavior
  - condition wait/signal ownership restoration
  - external thread accounting via `objc_thread_add` / `objc_thread_remove`
