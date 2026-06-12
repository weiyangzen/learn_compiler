# Research: sources/gcc/libgfortran/runtime/compile_options.c

## Purpose
Stores compiler-selected libgfortran runtime options and installs optional signal/backtrace handling. It is the bridge between front-end code generation flags and runtime-global behavior.

## Important APIs/data structures
- Global `compile_options_t compile_options` is the central option store.
- `set_options(int num, int options[])`: front-end entry point for standard warnings, pedantic mode, backtraces, signed zero, bounds checking, and FPE summary bits.
- `init_compile_options(void)`: establishes defaults expected to stay in sync with `gcc/fortran/options.c`.
- `set_convert(int conv)`, `set_record_marker(int val)`, `set_max_subrecord_length(int val)`: front-end setters for unformatted I/O policy.
- `backtrace_handler(int signum)` and static `show_signal(int signum)` implement signal reporting when backtraces are enabled.

## Control flow
- `set_options` conditionally copies the provided integer option vector into `compile_options`.
- When backtracing is enabled and `LIBGFOR_MINIMAL` is not set, it registers `backtrace_handler` on a platform-dependent set of fatal/core signals.
- `backtrace_handler` prevents recursive handling with `fatal_error_in_progress`, prints the signal banner, emits a backtrace through `show_backtrace(true)`, restores the default handler, then reraises the signal so process status matches the original fault.
- Setter helpers validate inputs and call `runtime_error` for invalid record-marker or subrecord-length values.

## Dependencies
- Includes `libgfortran.h` and `<signal.h>`.
- Depends on `st_printf`, `estr_write`, `show_backtrace`, and `runtime_error`.
- Controlled by the `LIBGFOR_MINIMAL` build variant and signal macro availability.

## Integration points
- Called by compiler-generated startup code to configure runtime semantics before user code executes.
- Feeds runtime I/O and diagnostics code via shared global state in `compile_options`.
- Cooperates with `error.c` backtrace/termination paths and `stop.c` FPE summary logic.

## Risks
- The comment requiring synchronization with front-end defaults is a maintenance hazard; mismatches would create silent semantic drift.
- Signal-handler code must stay async-signal-safe enough for crash paths; extra functionality here is risky.
- Recursive signal delivery is explicitly handled, but only with a simple static flag, so reentrancy assumptions remain fragile.

## Test/build signals
- Conditional compilation around `LIBGFOR_MINIMAL` and optional signals is a strong portability signal.
- Relevant tests should cover `-fbacktrace`, invalid record marker lengths, and front-end/runtime option propagation.
- There are no self-tests in-file; validation depends on libgfortran runtime and driver test suites.
