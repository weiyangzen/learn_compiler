# Research: sources/gcc/libgo/runtime/go-cgo.c

## Purpose
This runtime helper coordinates cgo-export entry with runtime initialization state. It ensures exported Go functions called from C block until the Go runtime is ready.

## Important APIs/Data Structures
The key items are `_cgo_wait_runtime_init_done`, `_cgo_notify_runtime_init_done`, the `pthread_cond_t`/`pthread_mutex_t` pair guarding initialization, and the global flag `runtime_iscgo` indicating that cgo code is linked in.

## Control Flow
Before entering an exported Go function, C code can call `_cgo_wait_runtime_init_done`; it fast-path checks the atomic flag and otherwise waits on the condition variable. Once runtime startup reaches the right phase, `_cgo_notify_runtime_init_done` locks the mutex, stores the completion flag with release ordering, broadcasts to all waiters, and unlocks.

## Dependencies
It depends on pthreads, runtime headers, and startup code calling the notify path at the right time. It mirrors logic from the upstream Go runtime’s cgo support.

## Integration Points
This file is critical for `-buildmode=c-archive` and similar scenarios where foreign code may call an exported Go function before normal `main` startup would have initialized the runtime.

## Risks
Incorrect placement of the notify call would deadlock exported entry points. Because the code aborts on pthread errors instead of recovering, environment-level threading misconfiguration becomes process-fatal.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
