# Research: sources/gcc/libgo/runtime/go-varargs.c

## Purpose
This file provides fixed-signature C wrappers around libc or kernel-facing variadic APIs that the Go compiler cannot call directly. It is the syscall/runtime escape hatch for `open`, `fcntl`, `ioctl`, `syscall`, and Linux `ptrace`.

## Important APIs/data structures
- `__go_open`, `__go_open64`, `__go_openat`: wrappers for varargs `open` family calls.
- `__go_fcntl`, `__go_fcntl_flock`, `__go_fcntl_uintptr`: `fcntl` wrappers, including a net-oriented `uintptr_t` ABI.
- `__go_ioctl`, `__go_ioctl_ptr`: integer and pointer forms of `ioctl`.
- `__go_syscall6`: generic six-argument syscall wrapper when `HAVE_SYSCALL`.
- `__go_ptrace`: Linux `ptrace` wrapper.
- `struct go_fcntl_ret { uintptr_t r; uintptr_t err; }`: packs result and errno for Go callers.

## Control flow
Most functions are direct one-line forwards. The only notable logic is in `__go_fcntl_uintptr`, which casts Go-sized integer arguments to C `int`, calls `fcntl`, then returns both the raw result and either `errno` or zero. `__go_syscall6` exposes `syscall(2)` with uniform `uintptr_t` arguments to match Go’s syscall ABI.

## Dependencies
- `config.h` feature probes such as `HAVE_OPEN64`, `HAVE_OPENAT`, `HAVE_SYSCALL`, `HAVE_SYS_PTRACE_H`.
- libc headers for `open`, `fcntl`, `ioctl`, `syscall`, and `ptrace`.
- `errno` for explicit error propagation in `__go_fcntl_uintptr`.

## Integration points
- Consumed by Go `syscall` and `net` packages where direct calls to C varargs functions are not representable by gccgo.
- Helps normalize ABI width by using `uintptr_t` where Go `int` and C `int` differ.

## Risks
- Narrowing casts from `uintptr_t` to `int` can truncate on misuse; correctness assumes callers only pass values valid for the underlying C ABI.
- Variadic wrappers preserve C signatures but not higher-level policy, so platform-specific argument conventions must still be correct at call sites.
- Error handling is inconsistent by design: most wrappers expose libc return values directly, while `__go_fcntl_uintptr` also returns `errno`.

## Test/build signals
- Several entrypoints are compiled only when configure checks find the underlying APIs.
- Coverage comes from syscall/net package tests and platform integration rather than local unit tests.
