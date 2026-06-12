# Research: sources/linux/tools/perf/bench/inject-buildid.c

## Purpose
This file benchmarks `perf inject -b` build-id injection by synthesizing perf data streams containing MMAP2 and SAMPLE records for real DSOs, feeding them to a forked perf inject command, and measuring time and memory usage.

## Important APIs/Data Structures
- `bench_inject_build_id()` is the entry point.
- `struct bench_data` stores child pid, input/output pipes, and reader thread.
- `struct bench_dso` stores collected DSO path and inode-like index.
- `collect_dso()` scans `/usr/lib/` with `nftw()` and keeps files that expose build IDs.
- Synthesis helpers create HEADER_ATTR, FORK, MMAP2, SAMPLE, and FINISHED_ROUND records.

## Control Flow
The entry point parses iteration, mmap, sample, and verbosity options, initializes sample type/header size, collects DSOs, then runs two benchmark loops: normal build-id injection and `--buildid-all`. Each iteration sets up pipes, forks a child that invokes `main()` as `perf inject -b` with stdin/stdout redirected, starts a reader thread to drain output, writes a perf header and synthetic records to the child, closes input to finish injection, waits for the child with `wait4()` to capture max RSS, and records elapsed time. The final output reports average total time, average time per event, and memory usage.

## Dependencies
The file depends on perf data/header/sample/synthetic-event/build-id/session/symbol utilities, `writen`, `filename__read_build_id`, `perf_event__synthesize_sample`, pthreads, pipes/fork/wait/resource usage, `nftw`, mmap constants, parse-options, and stats helpers.

## Integration Points
`bench_inject_build_id()` is declared in `bench.h` and belongs to the internals benchmark group. It re-enters perf's `main()` in the child process to run the real inject command, so it measures the same code path users invoke.

## Risks
The benchmark depends on `/usr/lib/` containing enough readable DSOs with build IDs; otherwise it cannot run. The child argv strings are allocated and not freed because the child exits. Pipe setup has several early failure paths with partial descriptors. Synthetic event sizes must remain consistent with perf record layouts and `bench_id_hdr_size` positioning.

## Test/Build Signals
Build requires perf inject-related utilities and pthread support. Runtime signals include DSO collection, successful child inject exits, output for both build-id modes, and sensible max RSS values. Sparse systems without build-id DSOs should report inability to collect DSOs.
