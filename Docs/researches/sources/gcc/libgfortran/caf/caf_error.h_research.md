# Research: sources/gcc/libgfortran/caf/caf_error.h

## Purpose
`caf_error.h` publishes the error-reporting contract used by the shared-memory coarray runtime. It is intentionally small: the header defines the public signatures and documents when a CAF operation should abort versus when it should set `STAT=`/`ERRMSG=` and return.

## Important APIs/data structures
- `caf_runtime_error(const char *format, ...)`
- `caf_internal_error(const char *format, int *stat, char *errmsg, size_t errmsg_len, ...)`
- `size_t` from `<stddef.h>` for `errmsg_len`

## Control flow
The header contains no executable logic, but its comments encode the calling convention:
- `caf_runtime_error` always emits a printf-style message and exits.
- `caf_internal_error` is dual-mode: with `stat`, it reports recoverably; without `stat`, it terminates.

## Dependencies
- Standard C types only.
- Implementation in `caf_error.c`.

## Integration points
Included directly by the shared-memory backend and support modules. It is the narrow API boundary that lets allocator, synchronization, supervisor, and team-management code share one diagnostic style without introducing a larger utility layer.

## Risks
- The contract is comment-driven; misuse by callers can still happen, especially around whether `errmsg` is valid when `errmsg_len > 0`.
- The interface does not expose typed CAF status codes, so callers remain responsible for setting specific standard status values after using the helper.

## Test/build signals
- Build-time signal is minimal because the header is simple.
- The main verification path is behavioral: callers that pass `STAT=` should return cleanly, while callers that omit it should terminate through the implementation.
