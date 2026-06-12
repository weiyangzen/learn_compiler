# Research: sources/gcc/libobjc/objc/thr.h

## Purpose
This header defines the public Objective-C thread, mutex, and condition-variable interface used by libobjc and external code. It abstracts backend threading support behind stable frontend types and functions.

## Important APIs/Data Structures
- `__objc_thread_exit_status` is a global status value exported by the thread subsystem.
- Priority macros define the public policy levels:
  - `OBJC_THREAD_INTERACTIVE_PRIORITY`
  - `OBJC_THREAD_BACKGROUND_PRIORITY`
  - `OBJC_THREAD_LOW_PRIORITY`
- `objc_thread_t` is an opaque thread identifier (`void *`).
- `struct objc_mutex` contains:
  - `owner`: current owning thread
  - `depth`: recursive acquisition depth
  - `backend`: backend-specific mutex state
- `struct objc_condition` contains backend-specific condition state.
- Frontend APIs cover:
  - mutex lifecycle and locking: `objc_mutex_allocate`, `objc_mutex_lock`, `objc_mutex_trylock`, `objc_mutex_unlock`, `objc_mutex_deallocate`
  - condition lifecycle and signaling: `objc_condition_allocate`, `objc_condition_wait`, `objc_condition_signal`, `objc_condition_broadcast`, `objc_condition_deallocate`
  - threads and TLS: `objc_thread_detach`, `objc_thread_exit`, `objc_thread_id`, `objc_thread_get_data`, `objc_thread_set_data`, `objc_thread_add`, `objc_thread_remove`
  - runtime hook: `objc_set_thread_callback`
  - backend bootstrap: `__objc_init_thread_system`
- `objc_thread_callback` is the notification hook type for the runtime becoming multi-threaded.

## Control Flow
- This file is declarative. It defines the public structure layout that `thr.c` mutates and the API entry points that frontend callers use.
- The implied control flow is:
  - detached thread startup dispatches an Objective-C selector on an object
  - recursive mutex ownership is tracked via `owner` and `depth`
  - condition waiting requires a mutex handoff/reacquire protocol
  - external threads must announce entry/exit through `objc_thread_add` / `objc_thread_remove`

## Dependencies
- Includes `objc.h` for `SEL` and `id`.
- Implementations live in `thr.c`, which in turn delegates to backend `__gthread_objc_*` routines from GCC threading support.

## Integration Points
- libobjc internal subsystems use these APIs for global runtime locking and auxiliary synchronization.
- External Objective-C-aware libraries can install the multi-threading callback to observe the transition from single-threaded to multi-threaded execution.
- Foreign threads integrating with Objective-C must use `objc_thread_add` and `objc_thread_remove` to keep runtime thread accounting correct.

## Risks
- The public definition of `struct objc_mutex` exposes ownership and recursion bookkeeping as ABI; backend/frontend mismatches would be hard failures.
- Recursive depth semantics are part of the contract, so alternative backends must preserve them.
- The comments imply correctness requirements that are easy to violate at call sites, especially the single-depth requirement for `objc_condition_wait`.

## Test/Build Signals
- Header guard `__thread_INCLUDE_GNU` and `extern "C"` confirm stable public inclusion.
- The presence of backend init and frontend declarations indicates tests should cover backend bootstrap, recursive locking, condition waits, TLS, and detached selector dispatch.
