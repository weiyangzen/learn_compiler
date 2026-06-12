# Research: sources/gcc/libgo/runtime/go-strerror.c

## Purpose
This file forces use of the XSI/POSIX `strerror_r` ABI on GNU systems even though the rest of libgo is compiled with `_GNU_SOURCE`. It exists to give Go runtime/syscall code a predictable integer-returning `strerror_r` wrapper.

## Important APIs/data structures
- `go_strerror(int errnum, char *buf, size_t buflen)`: the only exported wrapper.
- Optional external declaration of `strerror_r` when libc does not provide it and libgo supplies a fallback in `go-nosys.c`.

## Control flow
On Linux and GNU/Hurd, the file undefines `_GNU_SOURCE` and resets feature macros before including `<string.h>`. That causes glibc to expose the XSI signature instead of GNU’s `char *` variant. `go_strerror` then simply forwards to `strerror_r` and returns its integer status code.

## Dependencies
- libc `strerror_r`.
- Preprocessor feature-test macro behavior on glibc/Hurd.
- `go-nosys.c` fallback when `HAVE_STRERROR_R` is absent.

## Integration points
- Used where Go code needs a stable C error-string API without depending on libc-specific overloads.
- Prevents ABI ambiguity for syscall/runtime wrappers generated or called from Go.

## Risks
- The file assumes the local libc honors feature-test macros exactly as described; non-glibc implementations could expose different behavior.
- If build-system detection around `HAVE_STRERROR_R` is wrong, the wrapper may bind against an unexpected declaration.

## Test/build signals
- Entire behavior is compile-time driven by `__linux__`, `__gnu_hurd__`, and `HAVE_STRERROR_R`.
- Very small wrapper with no standalone tests in this file; practical coverage comes from runtime/syscall codepaths that format OS error messages.
