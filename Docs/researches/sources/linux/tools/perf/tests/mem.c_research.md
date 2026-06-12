# Research: sources/linux/tools/perf/tests/mem.c

## Purpose
This file tests formatting of memory data-source information, especially snoop and level strings for `union perf_mem_data_src`.

## Important APIs/data structures
The central structures are `union perf_mem_data_src` and `struct mem_info`. Tested APIs are `mem_info__new()`, `mem_info__data_src()`, `perf_mem__snp_scnprintf()`, `perf_mem__lvl_scnprintf()`, and `mem_info__put()`.

## Control flow
`test__mem()` initializes a data-source union and mutates its fields across cases: L4 hit, remote L4 hit, PMEM miss, remote PMEM miss, and forwarded remote RAM miss. `check()` builds a `mem_info`, formats snoop and level components into a buffer, releases the info object, and compares the result to the expected string.

## Dependencies
It depends on perf memory-event formatting helpers and Linux perf memory-source bit definitions.

## Integration points
The suite is `DEFINE_SUITE("Test data source output", mem)`. It protects textual output used by memory profiling reports.

## Risks
The test uses exact string comparisons, so any intentional wording or spacing change in memory formatting requires updating expectations. It reuses the same `src` union and only changes selected fields between cases.

## Test/build signals
Failures report the unexpected formatted output. Passing means snoop and level formatting combine correctly for the tested local/remote/cache/PMEM cases.
