# Research: sources/gcc/libgfortran/runtime/error.c

## Purpose
Implements libgfortran’s core runtime diagnostics and termination behavior, covering low-level stderr writes, backtrace-aware abort/exit paths, I/O status propagation, standard conformance notifications, and user-visible runtime errors/warnings.

## Important APIs/data structures
- Low-level output: `estr_write`, `estr_writev`, `st_printf`.
- Termination helpers: `sys_abort`, `exit_error`.
- Error-string helper: `gf_strerror`.
- Locus and recursion handling: `show_locus`, static `recursion_check`, thread-specific `recursion_key`.
- User-facing diagnostics: `os_error`, `os_error_at`, `runtime_error`, `runtime_error_at`, `runtime_warning_at`, `internal_error`.
- I/O-family mapping: `translate_error`, `generate_error_common`, `generate_error`, `generate_warning`.
- Standard-mode reporting: `notification_std`, `notify_std`.
- Key shared data structures include `st_parameter_common`, `struct iovec`, thread keys, and many `LIBERROR_*` / `IOPARM_*` constants.

## Control flow
- Async-signal-safe output primitives write directly to `STDERR_FILENO`; `st_printf` formats into a stack buffer before writing.
- `sys_abort` and `exit_error` optionally emit backtraces depending on `options.backtrace` and `compile_options.backtrace`.
- `recursion_check` guards against cascading failures during error processing, using thread-local state when gthreads are active and aborting on reentry.
- `generate_error_common` is the central I/O error state machine: it handles async-I/O special cases, preserves the first error, fills `IOSTAT`/`IOMSG`, sets return flags, and decides whether to return to user code or print a fatal runtime error.
- `generate_error` exits with status 2 only if `generate_error_common` says recovery is impossible.
- `notify_std` and `notification_std` map pedantic/allowed/warned standard bits to silence, warnings, or fatal errors.

## Dependencies
- Includes `libgfortran.h`, `io.h`, `async.h`, system headers for signals, locales, errno, threads, and time/resource types.
- Depends on `show_backtrace`, `filename_from_unit`, thread support macros, compile/runtime option globals, and async-I/O structures.
- Portable strerror handling is selected through `HAVE_STRERROR_L`, `HAVE_STRERROR_R`, and related locale macros.

## Integration points
- Nearly every runtime subsystem routes fatal or recoverable failures through this file.
- `compile_options.c` backtrace signal handling and `stop.c` error termination rely on these helpers.
- I/O statements populate `st_parameter_common` and call `generate_error`/`generate_warning` for standards-compliant propagation to `ERR`, `END`, `EOR`, `IOSTAT`, and `IOMSG`.

## Risks
- This is high blast-radius code: subtle changes affect process exit codes, message text, async-signal-safety, and language-semantics around I/O recovery.
- Thread-local recursion protection reduces but does not remove risk in mixed signal/thread failure scenarios.
- `st_printf` truncation size and non-locking stderr behavior are deliberate tradeoffs; changing them can introduce deadlocks or break tests.

## Test/build signals
- The file encodes many portable fallbacks and should be exercised across libc/thread/locale variants.
- Important tests include fatal runtime errors with and without `IOSTAT`, `ERR/END/EOR` handling, backtrace toggles, `IOMSG` population, async-I/O error forwarding, and pedantic standard diagnostics.
- Presence of many exported symbols and conditionals suggests ABI and behavior stability matter more than local implementation style.
