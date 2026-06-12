# Research: sources/llvm-project/compiler-rt/test/tsan/debug_alloc_stack.cpp

## Purpose
checks ThreadSanitizer debug diagnostics, metadata lookup, or debug-only reporting paths in `debug_alloc_stack.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `alloc_func`, `main`, `tid`, `num_frames`.
- Shared/static state includes `int thread_id`.
- Important runtime APIs exercised: `__tsan`, `free`, `malloc`, `pthread_create`, `pthread_join`, `read`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `alloc_func`, `main`, `tid`, `num_frames`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `pthread.h`, `stdint.h`, `stdio.h`, `stdlib.h`, `sys/types.h`
- POSIX pthread runtime
- ThreadSanitizer public interface hooks
- lit RUN pipeline: %clangxx_tsan -O0 %s -o %t; env %env_tsan_opts=stack_trace_format=DEFAULT %deflake %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK=12, REQUIRES=1, RUN=2.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`.
- Gating/retry metadata: system-darwin.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
