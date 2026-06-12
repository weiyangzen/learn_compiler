# Research: sources/gcc/libgcobol/posix/shim/errno.cc

## Purpose
`errno.cc` exposes the current thread-local C library `errno` value to COBOL code through a plain C ABI function.

## Important APIs/data structures
- `extern "C" int posix_errno()` returns `errno`.
- Includes only `<errno.h>`; there are no custom data structures.

## Control flow
Control flow is trivial: the caller invokes `posix_errno`, which reads the current `errno` macro expansion and returns the integer value unchanged.

## Dependencies
- Depends on the host libc’s `errno` implementation and thread-local behavior.

## Integration points
- Intended for use by COBOL POSIX wrappers or tests after a failing system call wrapper in the shim layer.
- Complements wrappers such as `posix_open`, `posix_stat`, and `posix_lseek`, which rely on conventional errno-based failure reporting.

## Risks
- Callers must read `errno` immediately after the failing operation; any intervening libc call can overwrite it.
- The wrapper returns a raw host errno number, so COBOL-side expectations must remain platform-compatible.

## Test/build signals
- Build success is nearly guaranteed if `<errno.h>` is available.
- Useful testing pairs this function with deliberate failing calls and verifies the observed errno matches the expected OS error.
