# Research: sources/gcc/libgfortran/runtime/stop.c

## Purpose
Implements normal and error termination for Fortran `STOP` and `ERROR STOP`, including optional reporting of signaling floating-point exceptions.

## Important APIs/data structures
- `report_exception(void)`: emits a note summarizing flagged IEEE-style exceptions based on `compile_options.fpe_summary`.
- `stop_numeric(int code, bool quiet)` and `stop_string(const char *string, size_t len, bool quiet)`.
- `error_stop_numeric(int code, bool quiet)` and `error_stop_string(const char *string, size_t len, bool quiet)`.
- Uses `struct iovec` for multi-part output and exception flags from `get_fpu_except_flags()`.

## Control flow
- `report_exception` exits early if FPE summaries are disabled or no relevant exception flags are set, otherwise builds an `iovec` list of symbolic exception names and writes it once.
- Normal `STOP` variants optionally report exceptions, print the stop message unless `quiet`, and call `exit`.
- `ERROR STOP` variants do the same but terminate through `exit_error`, preserving error-termination semantics.
- String `STOP` with `string == NULL` prints nothing beyond any exception summary.

## Dependencies
- Includes `libgfortran.h`, optional `<unistd.h>`, and `<string.h>`.
- Depends on `compile_options`, `get_fpu_except_flags`, `estr_writev`, `st_printf`, and `exit_error`.

## Integration points
- Invoked from compiler-generated code for `STOP` and `ERROR STOP`.
- Shares backtrace-aware termination behavior with `error.c` through `exit_error`.
- Ties into `fpu.c`/platform FPU support through exception flag reporting.

## Risks
- Exit-status semantics differ intentionally between `STOP` and `ERROR STOP`; changes here would affect language compliance and tests.
- Exception reporting is user-visible text and ordered by hardcoded checks, so message stability matters.
- Quiet mode suppresses messages but not actual termination, which callers must understand.

## Test/build signals
- Tests should distinguish normal versus error termination, numeric versus string payloads, quiet mode, and enabled FPE summaries.
- Platform-dependent FPU flag support should be exercised where available.
- The file cites Fortran 2008 requirements directly, signaling standards-driven behavior that should stay stable.
