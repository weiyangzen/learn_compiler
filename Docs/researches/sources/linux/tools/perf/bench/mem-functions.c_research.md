# Research: sources/linux/tools/perf/bench/mem-functions.c

## Purpose
This file implements perf memory microbenchmarks for `memcpy`, `memset`, and `mmap` page-touch behavior. It supports glibc defaults, x86_64 assembly variants, configurable buffer/page/chunk sizes, cycle or wall-clock timing, and multithreaded mmap tests.

## Important APIs/Data Structures
- Entry points are `bench_mem_memcpy()`, `bench_mem_memset()`, and `bench_mem_mmap()`.
- `struct bench_params` stores parsed size, total bytes, chunk size, loop count, page shift, and random seed.
- `struct bench_mem_info` describes a benchmark family: function table, operation callback, options, usage, and source allocation need.
- `struct function` describes each tested implementation and its init/fini/function pointers.
- `union bench_clock` abstracts cycle counter versus `gettimeofday()` timing.

## Control Flow
`bench_mem_common()` parses shared options, opens a cycles perf event if requested, validates size/chunk/page settings, and either runs all implementations or one named implementation. `__bench_mem_function()` allocates memory through function-specific init, runs the operation callback, prints throughput or cycles/byte, and frees resources. `do_memcpy()` prefaults source/destination and copies the configured total size in chunked loops. `do_memset()` prefaults destination and writes chunked patterns. `do_mmap()` spawns `nr_threads`, each repeatedly maps memory, optionally uses `MAP_POPULATE`, touches one byte per page with optional random offset, unmaps, and returns timing for aggregation.

## Dependencies
The file depends on perf syscalls, perf event open, stats, string parsing via `perf_atoll`, debug/header helpers, architecture memcpy/memset declaration headers, pthreads, mmap/hugetlb flags, Linux log2/time helpers, and bench formatting globals.

## Integration Points
The entry points are declared in `bench.h` and selected by perf bench memory subcommands. Architecture-specific function lists are injected through `mem-memcpy-arch.h` and `mem-memset-arch.h`, which include x86_64 asm definitions when enabled.

## Risks
Hugepage mappings can fail due to system configuration, and the code reports that as allocation failure. The cycle counter path requires perf events permission and kernel support. Pointer arithmetic on `void *` relies on compiler extensions used elsewhere in this codebase. Multithreaded mmap reports per-thread normalization, so output interpretation differs from single-thread copy/set tests.

## Test/Build Signals
Build signals include successful compilation with or without `HAVE_ARCH_X86_64_SUPPORT`. Runtime signals include `perf bench mem memcpy`, `memset`, and `mmap` accepting `--function help`, named x86 variants when built, page-size validation, cycle timing fallback errors, and throughput output in default/simple formats.
