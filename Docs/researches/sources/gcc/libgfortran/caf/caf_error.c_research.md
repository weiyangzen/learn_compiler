# Research: sources/gcc/libgfortran/caf/caf_error.c

## Purpose
`caf_error.c` centralizes error reporting for the shared-memory coarray backend. It provides one path for fatal runtime termination and another path for standard-conforming `STAT=`/`ERRMSG=` handling when operations are supposed to report errors without aborting.

## Important APIs/data structures
- `caf_runtime_error(const char *format, ...)`: prints a formatted runtime error to `stderr` and exits with `EXIT_FAILURE`.
- `caf_internal_error(const char *format, int *stat, char *errmsg, size_t errmsg_len, ...)`: either fills `stat`/`errmsg` and returns, or falls back to the fatal path.
- Internal helper `internal_caf_runtime_error` implementing the common formatting logic with `vfprintf`.

## Control flow
Fatal calls go through `internal_caf_runtime_error`, prefix the message with `Fortran runtime error:`, emit a trailing newline, and terminate the process. `caf_internal_error` branches on whether `stat` is present:
1. If `stat` is non-null, it sets `*stat = 1`, writes the formatted message into `errmsg` if provided, space-pads any unused tail, and returns.
2. If `stat` is absent, it escalates to the fatal helper and exits.

## Dependencies
- Standard C varargs and formatting facilities: `stdarg.h`, `stdio.h`, `string.h`, `stdlib.h`.

## Integration points
The file is used throughout `caf/shmem.c`, `alloc.c`, `teams_mgmt.c`, `supervisor.c`, and Windows thread-support code. It is the main consistency point for coarray backend diagnostics outside the older MPI backend.

## Risks
- `caf_internal_error` hardcodes `*stat = 1` before some callers overwrite it with a more specific CAF status.
- Formatting truncation is intentional; callers relying on full text in small `ERRMSG` buffers lose detail.
- Fatal reporting exits immediately and does not attempt wider coarray cleanup.

## Test/build signals
- Straightforward to validate with unit-style calls that check padding/truncation behavior.
- Runtime failures should show the common prefix and newline.
- Any backend code path using `STAT=` should preserve process liveness after this helper returns.
