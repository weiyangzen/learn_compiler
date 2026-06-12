# Research: sources/llvm-project/compiler-rt/test/tsan/debugging.cpp

## Purpose
checks ThreadSanitizer debug diagnostics, metadata lookup, or debug-only reporting paths in `debugging.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `__tsan_on_report`, `my_global`.
- Shared/static state includes `long my_global`, `int count`, `int tid`, `int size, write, atomic`, `int running`, `int parent_tid`.
- Important runtime APIs exercised: `__tsan`, `pthread_create`, `pthread_join`, `read`, `write`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `main`, `__tsan_on_report`, `my_global`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `pthread.h`, `stdint.h`, `stdio.h`, `stdlib.h`, `string.h`
- POSIX pthread runtime
- ThreadSanitizer public interface hooks
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t; %deflake %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK=14, RUN=2.
- Expected output/report markers include `ThreadSanitizer: reported`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
