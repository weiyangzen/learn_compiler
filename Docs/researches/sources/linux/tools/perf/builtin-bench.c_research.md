# Research: sources/linux/tools/perf/builtin-bench.c

## Purpose

This file is the top-level dispatcher for `perf bench`. It defines benchmark collections, maps collection and benchmark names to implementation functions, parses common bench options, and runs one benchmark, a whole collection, or all collections.

## Important APIs and Data Structures

`bench_fn_t` is the common benchmark function type. `struct bench` stores a benchmark name, summary, and function pointer. `struct collection` stores a collection name, summary, and array of benchmarks.

The file declares arrays for `sched`, `syscall`, `mem`, `futex`, optional `numa`, optional `epoll`, `internals`, `breakpoint`, and `uprobe` benchmarks. Exported globals `bench_format` and `bench_repeat` are consumed by individual benchmark files. Common options are `--format default|simple` and `--repeat`.

## Control Flow

`cmd_bench()` sets unbuffered localized output, parses common options, validates format and repeat count, and dispatches based on positional arguments. With no valid collection it prints usage. With `all` it calls `run_all_collections()`. With a collection and `all` it calls `run_collection()`. With a specific collection and benchmark it calls `run_bench()`.

`run_bench()` builds a process name of `collection-benchmark`, sets it with `prctl(PR_SET_NAME)`, rewrites `argv[0]`, and calls the benchmark function. `run_collection()` iterates through benchmarks until a `NULL` function, allowing the synthetic `all` row to terminate collection execution.

## Dependencies

This file depends on `bench/bench.h` declarations for all benchmark entry points, parse-options, locale setup, `prctl()`, and perf utility allocation helpers such as `zalloc()` and `scnprintf()`. Conditional collections depend on build-time feature macros.

## Integration Points

`cmd_bench()` is the perf builtin entry for the `bench` subcommand. Individual benchmark files integrate by exporting functions referenced in the static arrays. `bench_format` is the shared formatting contract between the dispatcher and benchmark implementations.

## Risks

The static registration tables must stay synchronized with declarations and build feature guards, otherwise link failures or missing benchmark names occur. `run_all_collections()` iterates over the `all` collection whose `benchmarks` pointer is `NULL`; this is tolerated by `for_each_bench()` but means the collection prints no work. `run_bench()` uses `BUG_ON()` for allocation failure.

## Test and Build Signals

Build coverage is broad because this file references many benchmark symbols. Feature-guarded builds should verify optional `numa` and `epoll` entries. Runtime smoke tests include `perf bench`, `perf bench sched`, `perf bench sched pipe --loop 1`, `perf bench syscall basic --loop 1`, and `perf bench -f simple sched pipe --loop 1`. Invalid format and repeat-zero cases should produce diagnostics without running a benchmark.
