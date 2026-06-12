# Research: sources/gcc/libgfortran/runtime/minimal.c

## Purpose
Provides a reduced libgfortran runtime implementation for constrained targets, currently specialized for `__nvptx__`, by inlining only the minimal environment, argument, error, and stop handling needed without the full host runtime stack.

## Important APIs/data structures
- Re-declares global `options_t options`.
- Reimplements `stupid_function_name_for_static_linking`, `set_args`, `get_args`.
- Minimal diagnostics: `estr_write`, `st_printf`, `sys_abort`, `exit_error`, `show_locus`, `os_error`, `os_error_at`, `runtime_error`, `runtime_error_at`, `runtime_warning_at`, `internal_error`.
- Stop support: `stop_numeric`, `stop_string`, `error_stop_string`, `error_stop_numeric`.
- Uses a simplified `recursion_check` with a static magic constant instead of thread-local state.

## Control flow
- The file selectively copies logic from `environ.c`, `main.c`, `error.c`, and `stop.c` but strips features such as backtraces, filename lookup, and FPE exception summaries.
- Diagnostics print directly using `estr_vprintf`/`write`, then terminate through `exit` or `abort`.
- `report_exception` is stubbed away with a macro.

## Dependencies
- Includes `libgfortran.h`, string helpers, and optional `<unistd.h>`.
- Build selection is explicit: only `__nvptx__` defines `estr_vprintf`; other targets hit `#error TODO`.

## Integration points
- Acts as an alternate runtime build variant when the full runtime is unavailable or undesirable.
- Mirrors ABI-visible entry points from the full runtime so front-end generated code can still link.

## Risks
- The target guard is intentionally narrow; any accidental use on non-`__nvptx__` targets fails the build.
- Functionality diverges from the full runtime, so semantic mismatches can accumulate if one copy changes without the other.
- The simplified recursion guard is process-global, not thread-local.

## Test/build signals
- Build-time success on `__nvptx__` is itself a primary signal.
- Integration tests should confirm that minimal builds preserve exported symbol contracts and basic termination messaging.
- Because the file is a forked subset of several full-runtime files, drift tests comparing key diagnostics and exit codes would be valuable.
