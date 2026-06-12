# Research: sources/linux/tools/perf/util/iostat.c

## Purpose
Provides weak default stubs for the perf iostat extension so generic perf stat code can link on platforms without iostat support.

## Important APIs/Data Structures
Defines global `iostat_mode = IOSTAT_NONE` and weak versions of `iostat_prepare`, `iostat_parse`, `iostat_list`, `iostat_release`, `iostat_print_header_prefix`, `iostat_print_metric`, `iostat_prefix`, and `iostat_print_counters`.

## Control Flow
If no platform-specific implementation overrides these weak symbols, parsing reports that iostat mode is unsupported, prepare returns failure, and display/release functions are no-ops.

## Dependencies
Depends on `util/iostat.h` and `util/debug.h` for declarations and diagnostics.

## Integration Points
Allows common perf stat sources to call iostat hooks unconditionally while architecture/platform builds can provide strong replacements elsewhere.

## Risks
Silent no-op stubs can hide missing platform support unless parse/prepare return values are checked. Strong-symbol implementations must match these signatures exactly.

## Test/Build Signals
Build signal is successful linking without platform iostat objects. Runtime signal on unsupported platforms is the `iostat mode is not supported on current platform` error from `iostat_parse()`.
