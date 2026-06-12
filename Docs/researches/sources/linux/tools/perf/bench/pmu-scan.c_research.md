# Research: sources/linux/tools/perf/bench/pmu-scan.c

## Purpose
This file benchmarks perf PMU sysfs scanning and validates that repeated scans return consistent PMU metadata.

## Important APIs/Data Structures
- `bench_pmu_scan()` is the entry point.
- `struct pmu_scan_result` stores PMU name, alias count, format count, cap count, and core-PMU flag from a baseline scan.
- `save_result()` performs the baseline full scan and stores expected metadata.
- `check_result(bool core_only)` verifies subsequent scans against the baseline.
- `run_pmu_scan()` measures core-only and full PMU scan paths.

## Control Flow
The entry point parses the iteration count and calls `run_pmu_scan()`. The run helper saves baseline PMU data through `perf_pmus__scan()`, destroys the cache, then performs two phases: `perf_pmus__scan_core(NULL)` for core PMUs and `perf_pmus__scan(NULL)` for all PMUs. Each iteration times the scan, checks PMU cap/alias/format counts against the saved baseline, destroys the cache, and updates stats. It prints average scan time for each phase, then frees saved result names.

## Dependencies
The file depends on perf PMU/PMU-list APIs, stats helpers, debug/info output, parse-options, list traversal, Linux err/atomic/time headers, and errno/stdio.

## Integration Points
`bench_pmu_scan()` is declared in `bench.h` and belongs to the perf bench internals group. It directly exercises the PMU discovery cache and sysfs parser used throughout perf.

## Risks
The same `stats` object is used for both phases without reinitialization between core-only and full scans, so the second printed average includes prior samples. PMU metadata may change if sysfs devices appear/disappear during the benchmark. The baseline stores counts rather than full content, so it catches count drift but not alias/format identity changes.

## Test/Build Signals
Build signal is successful linkage with PMU discovery APIs. Runtime signals include average core/full scan timings and no mismatch errors for stable sysfs PMU state.
