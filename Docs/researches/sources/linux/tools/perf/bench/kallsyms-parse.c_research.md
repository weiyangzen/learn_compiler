# Research: sources/linux/tools/perf/bench/kallsyms-parse.c

## Purpose
This file benchmarks parsing `/proc/kallsyms` through perf's kallsyms parser.

## Important APIs/Data Structures
- `bench_kallsyms_parse()` is the entry point.
- `do_kallsyms_parse()` runs timed iterations and computes stats.
- `bench_process_symbol()` is a no-op callback matching the `kallsyms__parse()` interface.
- `iterations` controls the number of parse runs.

## Control Flow
The entry point parses the iteration count and calls `do_kallsyms_parse()`. The helper initializes stats, then for each iteration records start time, calls `kallsyms__parse("/proc/kallsyms", NULL, bench_process_symbol)`, records elapsed time, and updates stats. It prints average parse time and standard deviation in milliseconds.

## Dependencies
The benchmark depends on `symbol/kallsyms.h`, perf stats, parse-options, time constants, and `bench.h`.

## Integration Points
`bench_kallsyms_parse()` is declared in `bench.h` and lives in the perf bench internals group. It directly measures the parser used by symbolization and kernel map setup code.

## Risks
Runtime depends on permission and availability of `/proc/kallsyms`. The no-op callback isolates parser traversal cost but does not measure downstream symbol processing. Kernel symbol visibility settings can affect input size and benchmark comparability.

## Test/Build Signals
Build signal is successful linkage with kallsyms parser utilities. Runtime signal is average `kallsyms__parse` timing or an error return if parsing fails.
