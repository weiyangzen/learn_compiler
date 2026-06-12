# Research: sources/linux/tools/testing/selftests/powerpc/benchmarks/mmap_bench.c

## Purpose
Benchmarks mapping and optionally page-faulting a large anonymous memory area over many iterations.

## Important APIs/Data Structures
Defines memory sizing constants, `pg_fault`, `iterations`, option parsing, `usage`, and `test_mmap` wrapped by `test_harness`.

## Control Flow
`main` parses flags, then `test_mmap` loops over `mmap`/`munmap` and optionally touches pages to force faults, timing the result for output.

## Dependencies
Depends on `mmap`, `munmap`, timing APIs, getopt, and the PowerPC test harness.

## Integration Points
Built by the benchmark Makefile as a memory-management microbenchmark for the PowerPC collection.

## Risks
Memory size and page-size assumptions can be costly on small systems. Page fault mode is sensitive to overcommit, NUMA placement, and transparent huge pages.

## Test/Build Signals
Pass is a zero-exit harness run with timing output. Failures indicate mmap/munmap errors or invalid options.
