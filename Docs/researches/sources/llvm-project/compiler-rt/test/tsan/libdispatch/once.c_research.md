# Research: sources/llvm-project/compiler-rt/test/tsan/libdispatch/once.c

## Purpose
exercises ThreadSanitizer handling of libdispatch queue, group, source, or I/O synchronization semantics in `once.c`.

## Important APIs/Data Structures
- Declared/defined symbols: `f`, `main`, `global2`, `global`.
- Shared/static state includes `long global`, `long global2`, `static dispatch_once_t once_token`, `static dispatch_once_t once_token2`, `long x2 = global2`.
- Important runtime APIs exercised: `dispatch_once`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `f`, `main`, `global2`, `global`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `../test.h`
- system/library include(s): `dispatch/dispatch.h`
- POSIX pthread runtime
- libdispatch/Blocks runtime
- lit RUN pipeline: %clang_tsan %s -o %t; %run %t 2>&1 | FileCheck %s --implicit-check-not='ThreadSanitizer'

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Timing-dependent scheduling may make the test sensitive to slow or overloaded bots.
- Depends on libdispatch and Blocks support; missing runtime features should be handled by lit gating.

## Test/Build Signals
- Directive summary: CHECK=2, RUN=2.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
