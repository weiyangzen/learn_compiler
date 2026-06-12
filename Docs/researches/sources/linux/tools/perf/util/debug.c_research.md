# Research: sources/linux/tools/perf/util/debug.c

## Purpose
`debug.c` implements perf's shared debug and diagnostic output behavior. It manages verbosity variables, output files, timestamped messages, raw event dumps, libapi print hooks, libtraceevent log levels, quiet mode, and stack dumping for diagnostics and signal handlers.

## Important APIs/Data Structures
- Global state includes `verbose`, `quiet`, `dump_trace`, `debug_ordered_events`, `debug_data_convert`, `debug_kmaps`, `debug_peo_args`, and `debug_type_profile`.
- Output APIs include `debug_file()`, `debug_set_file()`, `debug_set_display_time()`, `eprintf()`, `veprintf()`, `eprintf_time()`, `pr_stat()`, `dump_printf()`, and `trace_event()`.
- Option APIs include `perf_debug_option()`, `perf_quiet_option()`, and `perf_debug_setup()`.
- Stack helpers include `__dump_stack()`, `dump_stack()`, and `sighandler_dump_stack()`.

## Control Flow
Debug macros in `debug.h` route to `eprintf()` or `eprintf_time()`. `veprintf()` checks a variable against the requested level, then either displays through the browser helpline or writes to the configured debug file with an optional wall-clock timestamp. `perf_debug_option()` parses sublevel options and clamps `verbose`; if libtraceevent is new enough, it maps verbosity to libtraceevent log levels.

`trace_event()` prints binary event data only when `dump_trace` is enabled. `perf_quiet_option()` disables the debug variables. Stack dumping creates a live machine/thread context for symbolized frames when possible and falls back to `backtrace_symbols_fd()` if supported.

## Dependencies
- Perf UI helpline, browser state, color output, binary printing, symbol/map/thread/machine resolution, srcline output, env, target, synthetic events, and parse-sublevel-options.
- Optional backtrace support through `execinfo.h`.
- Optional libtraceevent logging.

## Integration Points
- `debug.h` macros make this the central logging backend for perf utilities.
- `perf_debug_setup()` installs wrappers for libapi logging.
- `dump_trace` output is used by auxtrace and raw-event inspection paths.
- Signal handling can install `sighandler_dump_stack()` for crash diagnostics.

## Risks
- `debug_file()` defaults to stderr but emits a one-time warning if it was not configured.
- Browser helpline redirection changes where warnings appear unless `debug=stderr` is set.
- `__dump_stack()` notes that its symbolized path is not async-signal-safe, so signal contexts can be fragile.
- Quiet mode sets many variables to `-1`; code treating them as booleans needs explicit reset handling.

## Test/Build Signals
- Test debug sublevel parsing for valid/invalid values, quiet mode, and stderr redirection.
- Build with and without backtrace and libtraceevent support.
- Runtime checks should confirm raw event dumps appear only under `dump_trace` and timestamp prefixes appear only after `debug_set_display_time(true)`.
