# Research: sources/linux/tools/perf/util/debug.h

## Purpose
`debug.h` declares perf's shared diagnostic interface and logging macros. It exposes debug globals, level-based printing helpers, UI warning/error functions, raw event dumps, debug option parsing, and stack dump entry points.

## Important APIs/Data Structures
- Extern globals: `verbose`, `quiet`, `dump_trace`, `debug_kmaps`, `debug_peo_args`, `debug_ordered_events`, `debug_data_convert`, and `debug_type_profile`.
- Macros `pr_err`, `pr_warning`, `pr_warning_once`, `pr_info`, `pr_debug`, `pr_debug2`, `pr_debug3`, `pr_debug4`, `pr_debug2_peo`, `pr_time_N`, and ordered-events time macros wrap the implementation functions.
- Functions include `dump_printf()`, `trace_event()`, `ui__error()`, `ui__warning()`, `pr_stat()`, `eprintf()`, `eprintf_time()`, `veprintf()`, debug option/lifecycle helpers, and stack dump helpers.

## Control Flow
Call sites use macros rather than calling `eprintf()` directly. The macro captures `pr_fmt()` and the relevant debug variable, while `debug.c` decides whether to emit output, where to emit it, and whether to include timestamps.

## Dependencies
- Standard varargs, bool, stdio, and Linux compiler annotations.
- Forward declares `union perf_event` for raw event dumping without pulling full event definitions.

## Integration Points
- Included broadly across perf util code, including data, conversion, CoreSight, debuginfo, and export modules.
- `ui__warning_once()` mirrors the warning-once behavior used for user-facing warnings.

## Risks
- Macros evaluate formatting arguments when called in normal C expression context; side effects in arguments should be avoided.
- `pr_warning_once` and `ui__warning_once` use function-local statics, so each call site warns once per process.
- `pr_debug2_peo` changes level based on `debug_peo_args`, making perf-event-open logging behavior distinct from normal verbosity.

## Test/Build Signals
- Compile many call sites to catch format annotation issues.
- Exercise logging with browser UI, stderr redirection, quiet mode, and raw dump mode.
