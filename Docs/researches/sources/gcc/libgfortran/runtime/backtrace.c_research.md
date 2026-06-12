# Research: sources/gcc/libgfortran/runtime/backtrace.c

## Purpose
- Implements libgfortran’s runtime backtrace support, including the Fortran `BACKTRACE` intrinsic and crash-path stack reporting.

## Important APIs/Data Structures
- Key functions: `has_gfortran_prefix`, `error_callback`, `simple_callback`, `full_callback`, `show_backtrace`, and exported `backtrace`.
- Uses a local `struct mystate` to track frame count, fallback mode, and whether execution is inside a signal handler.
- Integrates with libbacktrace through `backtrace_create_state`, `backtrace_full`, and `backtrace_simple`.

## Control Flow
- `show_backtrace` lazily initializes and caches a libbacktrace state object, then chooses symbolic or simple backtrace mode based on target support and signal-handler safety.
- `full_callback` suppresses internal gfortran frames and stops once it reaches `main`.
- `error_callback` falls back to the simple path on libbacktrace internal errors and uses async-signal-safe output rules when called from a signal handler.

## Dependencies
- Depends on `libgfortran.h`, `gthr.h`, `string.h`, `errno.h`, optional `unistd.h`, and libbacktrace headers.
- Uses libgfortran output helpers such as `st_printf`, `estr_writev`, `gf_strerror`, and `gfc_itoa`.

## Integration Points
- Called by the frontend-lowered `BACKTRACE` intrinsic through the exported `backtrace()` symbol.
- Also serves libgfortran runtime diagnostics when exceptions or fatal paths want a backtrace dump.

## Risks
- Signal-handler safety constraints shape the design; using non-async-signal-safe operations in the wrong branch would be a serious runtime bug.
- Frame filtering is name-prefix based, so changes in symbol naming conventions could expose or hide internal frames unexpectedly.
- Cached state initialization is intentionally lock-free via atomics and libbacktrace’s thread-safety guarantees, which assumes those guarantees hold across supported targets.

## Test/Build Signals
- Useful tests include normal symbolic backtraces, forced fallback to simple backtraces, and signal-handler-triggered reporting.
- Build success depends on libbacktrace availability and the target-specific `BACKTRACE_SUPPORTED` / `BACKTRACE_USES_MALLOC` configuration.
