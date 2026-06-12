# Research: sources/gcc/libgo/runtime/go-unsetenv.c

## Purpose
This file implements the C helper behind `syscall.Unsetenv` for libgo. It converts a Go `String` key into a form safe for libc `unsetenv`.

## Important APIs/data structures
- `unsetenv_c(String)` exported as `syscall.unsetenv__c`.
- Uses `String` from `runtime.h`.
- Temporary heap buffer `kn` when the incoming Go string is not NUL-terminated.

## Control flow
The function normalizes a null string pointer to `""`, then under `HAVE_UNSETENV` checks whether `ks[k.len]` is already a terminating NUL. If not, it allocates `k.len + 1`, copies the bytes, and passes the copied buffer to `unsetenv`. On allocation failure it calls `runtime_throw`. Any temporary buffer is freed before return.

## Dependencies
- `config.h` for `HAVE_UNSETENV`.
- libc `unsetenv`, `malloc`, and `free`.
- `runtime.h` for `String`, `byte`, and `runtime_throw`.

## Integration points
- Called from Go syscall/environment support where Go strings may not be C-terminated.
- Keeps libc interaction on the C side so Go code does not need unsafe C varargs or direct ABI handling.

## Risks
- The NUL-termination probe reads `ks[k.len]`, so callers must provide a valid accessible byte just past the logical string when the data comes from Go-managed storage; the runtime evidently relies on that representation being safe.
- Behavior is a no-op if `HAVE_UNSETENV` is absent, which may leave platform-specific gaps.

## Test/build signals
- Build is feature-gated by `HAVE_UNSETENV`.
- Runtime coverage is indirect through environment-variable tests in syscall/os layers rather than dedicated local tests.
