# Research: sources/llvm-project/compiler-rt/test/tsan/bench_shadow_flush.cpp

## Purpose
acts as a ThreadSanitizer microbenchmark or stress workload rather than a diagnostic-only regression in `bench_shadow_flush.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `mem_size`, `stride`, `niter`, `stride2`.
- Shared/static state includes `int niter = 1`, `int stride2 = 1`.
- Important runtime APIs exercised: `mmap`, `read`.

## Control Flow
Key execution symbols are `main`, `mem_size`, `stride`, `niter`, `stride2`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `mmap`, `read`.

## Dependencies
- system/library include(s): `pthread.h`, `stdlib.h`, `stddef.h`, `unistd.h`, `stdio.h`, `time.h`, `sys/mman.h`
- Linux/glibc interceptors
- lit RUN pipeline: %clangxx_tsan %s -o %t; %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Address-space layout and mapping limits can affect reproducibility, especially under constrained runners.

## Test/Build Signals
- Directive summary: CHECK=1, RUN=2.
- Expected output/report markers include `DONE`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
