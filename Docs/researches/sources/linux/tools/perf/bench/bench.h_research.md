# Research: sources/linux/tools/perf/bench/bench.h

## Purpose
This header is the shared interface for perf benchmark commands. It declares benchmark entry points, shared timing globals, benchmark output format constants, and compatibility helpers.

## Important APIs/Data Structures
- Declares `bench__start`, `bench__end`, and `bench__runtime` as shared `struct timeval` globals.
- Declares entry points such as `bench_numa`, `bench_sched_messaging`, memory benchmarks, futex benchmarks, epoll benchmarks, internals benchmarks, breakpoint benchmarks, uprobe benchmarks, and `bench_pmu_scan`.
- Defines `BENCH_FORMAT_DEFAULT`, `BENCH_FORMAT_SIMPLE`, and `BENCH_FORMAT_UNKNOWN` plus their string names.
- Declares global `bench_format` and `bench_repeat`.
- Provides fallback `pthread_attr_setaffinity_np()` when the platform lacks it.

## Control Flow
The header has no primary runtime flow. Its fallback affinity helper returns success without applying affinity, allowing benchmarks to build on systems without `pthread_attr_setaffinity_np`.

## Dependencies
It includes `<sys/time.h>` and conditionally `<pthread.h>`/`<linux/compiler.h>`. It also defines `MADV_HUGEPAGE` and `MADV_NOHUGEPAGE` compatibility constants if libc lacks them.

## Integration Points
The perf bench command dispatcher calls the declared benchmark functions. Individual benchmark files use the shared format constants, repeat count, and timing globals to produce consistent output.

## Risks
The fallback affinity function silently disables affinity, which changes benchmark semantics on unsupported platforms. Any new benchmark must add a prototype here to be visible to the dispatcher. The transparent hugepage constants must stay compatible with kernel ABI values.

## Test/Build Signals
Build signal is successful compilation of all benchmark translation units against the prototypes. Runtime signals include benchmarks honoring `bench_format` and `bench_repeat`, and portable builds on systems without newer glibc THP constants or pthread affinity APIs.
