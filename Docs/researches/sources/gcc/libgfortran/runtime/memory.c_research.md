# Research: sources/gcc/libgfortran/runtime/memory.c

## Purpose
Supplies fatal-on-failure allocation wrappers used across libgfortran, including overflow-aware array allocation.

## Important APIs/data structures
- `xmalloc(size_t n)`.
- `xmallocarray(size_t nmemb, size_t size)`.
- `xcalloc(size_t nmemb, size_t size)`.
- `xrealloc(void *ptr, size_t size)`.
- Uses `errno` and `os_error` for failure reporting.

## Control flow
- Zero-byte requests are normalized to allocate at least one byte.
- `xmallocarray` detects multiplication overflow with `__builtin_mul_overflow`, sets `errno = ENOMEM`, and aborts via `os_error`.
- All wrappers call the underlying libc allocator and abort immediately on failure instead of returning `NULL`.

## Dependencies
- Includes `libgfortran.h` and `<errno.h>`.
- Depends on `os_error` from the runtime error subsystem.

## Integration points
- These wrappers are used by many other runtime files to avoid repetitive null checks and to give uniform fatal diagnostics.
- `convert_char.c`, `deep_copy.c`, `environ.c`, and generic packers in this file set all rely on them.

## Risks
- Fatal-on-failure semantics simplify callers but remove any chance of recovery; changing that would have wide consequences.
- The use of `__builtin_mul_overflow` assumes compiler support consistent with GCC’s build expectations.

## Test/build signals
- The overflow path in `xmallocarray` is the main logic that deserves targeted coverage.
- Since these wrappers terminate on failure, tests usually need harnesses that assert exit status and message text rather than returning values.
- The code is otherwise portable and intentionally minimal.
