# Research: sources/linux/tools/perf/util/iostat.h

## Purpose
Defines the public perf iostat hook interface used by stat code and platform-specific implementations.

## Important APIs/Data Structures
Declares `enum iostat_mode_t`, global `iostat_mode`, callback type `iostat_print_counter_t`, and all prepare/parse/list/release/prefix/print functions.

## Control Flow
Stat option parsing sets mode through `iostat_parse`; setup calls `iostat_prepare`; reporting paths call prefix, header, metric, and counter print hooks; teardown calls `iostat_release`.

## Dependencies
Depends on parse-options, stat, parse-events, and evlist/evsel declarations.

## Integration Points
This is the stable contract between generic perf stat UI flow and architecture-specific iostat support.

## Risks
The interface passes several mutable perf stat structures, so implementations must not assume ownership. Mode values are global and can affect unrelated stat runs in the same process if not reset by callers.

## Test/Build Signals
Compile signal is that generic stat code builds whether only weak stubs or a strong implementation is present. Runtime tests should exercise `--iostat` parse, list mode, run mode, and formatted counter output on supported platforms.
