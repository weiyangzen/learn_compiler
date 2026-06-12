# Research: sources/linux/kernel/futex/syscalls.c

## Purpose
`syscalls.c` exposes futex functionality to userspace. It implements robust-list syscalls, legacy `futex(2)` command dispatch, futex2 `waitv`, `wake`, `wait`, and `requeue` syscalls, compat robust-list handlers, and the 32-bit-time legacy futex variant.

## Important APIs/Data Structures
- Robust-list syscalls are `set_robust_list`, `get_robust_list`, and compat equivalents.
- `do_futex()` dispatches legacy futex commands to internal helpers.
- Timeout helpers are `futex_cmd_has_timeout()`, `futex_init_timeout()`, `futex2_setup_timeout()`, and `futex2_destroy_timeout()`.
- Futex2 parsing is centralized in `futex_parse_waitv()`, which fills `struct futex_vector` entries.
- Syscall front ends include `futex`, `futex_waitv`, `futex_wake`, `futex_wait`, `futex_requeue`, and `futex_time32`.

## Control Flow
`set_robust_list()` stores the current task's robust-list head after validating the expected header size. `get_robust_list()` locates the requested task under RCU, serializes with exec using `exec_update_lock`, checks ptrace read permission, and copies the robust-list head and size to userspace.

The legacy `futex` syscall parses timeouts only for commands that use them, converts timeout semantics with `futex_init_timeout()`, and calls `do_futex()`. `do_futex()` normalizes operation flags with `futex_to_flags()`, rejects unsupported realtime-clock combinations, and switches command IDs to wait, wake, requeue, wake-op, PI lock/unlock/trylock, and wait-requeue-PI helpers.

Futex2 syscalls validate `FUTEX2_VALID_MASK`, normalize flags with `futex2_to_flags()`, validate value widths, set up absolute realtime or monotonic timers, and call the shared wait/wake/requeue internals. `futex_waitv()` allocates an array of `struct futex_vector`, parses each waiter, waits for any one to wake, then frees the array.

## Dependencies
This file depends on syscall macros, time namespace conversion, robust-list UAPI structs, ptrace permission checks, task lookup, user-copy helpers, and all internal futex helpers declared in `futex.h`.

## Integration Points
- `waitwake.c` provides `futex_wait()`, `__futex_wait()`, `futex_wait_multiple()`, `futex_wake()`, and `futex_wake_op()`.
- `requeue.c` provides `futex_requeue()` and `futex_wait_requeue_pi()`.
- `pi.c` provides `futex_lock_pi()` and `futex_unlock_pi()`.
- `core.c` consumes robust-list pointers during task exit cleanup.

## Risks
- Timeout semantics differ by operation: `FUTEX_WAIT` uses a relative timeout converted against `ktime_get()`, while bitset and futex2 waits use absolute time with time namespace conversion.
- Robust-list access to another task must remain synchronized with exec credentials and ptrace checks.
- Futex2 currently implements only 32-bit futex words despite size flags existing; validation must reject unsupported sizes and oversized values.
- Legacy and futex2 paths share internal helpers but have different flag encodings and strictness, so conversion errors can alter ABI behavior.

## Test/Build Signals
- Build signals include syscall tables for legacy futex, futex2 calls, `CONFIG_COMPAT`, and `CONFIG_COMPAT_32BIT_TIME`.
- Runtime signals include robust-list set/get permission tests, all legacy futex command variants, futex2 wait/wake/waitv/requeue tests, timeout clock tests, invalid flag/value tests, and compat ABI tests.
