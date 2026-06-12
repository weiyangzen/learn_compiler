# Research: sources/linux/tools/testing/selftests/turbostat/added_perf_counters.py

## Purpose
This Python selftest verifies that turbostat can add accessible perf counters as columns and that the resulting normal and debug output headers contain the expected columns.

## Important APIs and Data Structures
`PerfCounterInfo` formats perf event names and turbostat `--add` descriptors. `PERF_COUNTERS_CANDIDATES` lists MSR and cstate events. Helpers include `check_perf_access()`, `gen_user_friendly_cmdline()`, and `check_columns_or_fail()`.

## Control Flow
The script probes each candidate with `perf stat`, keeps readable counters, locates `turbostat` and `timeout`, builds `--add perf/...` arguments with CPU/core/package scope, runs turbostat under SIGINT timeout, checks stdout header columns, appends `--debug`, and checks debug-only default columns plus added counters.

## Dependencies
It depends on `perf`, `turbostat`, `timeout`, readable perf events, Python subprocess support, and platform PMU/cstate exposure.

## Integration Points
It is a turbostat selftest that validates the CLI contract between Linux perf event naming and turbostat's dynamic perf column support.

## Risks
It exits 0 on skip conditions, so missing perf access is treated as non-fatal. Header comparison is exact for column presence/count and may fail if turbostat output format changes. Hardware-dependent counters can reduce coverage.

## Test/Build Signals
Success prints `OK` for normal and debug runs. Missing tools or turbostat command failure exits 1; no readable counters prints SKIP and exits 0.
