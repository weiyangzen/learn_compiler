# Research: sources/llvm-project/compiler-rt/test/tsan/libdispatch/groups-leave.c

## Purpose
exercises ThreadSanitizer handling of libdispatch queue, group, source, or I/O synchronization semantics in `groups-leave.c`.

## Important APIs/Data Structures
- Declared/defined symbols: `callback`, `main`, `global2`, `sem`, `global`.
- Shared/static state includes `dispatch_semaphore_t sem`, `long global`, `long global2`.
- Important runtime APIs exercised: `dispatch_async`, `dispatch_group`, `dispatch_semaphore`, `read`, `signal`.

## Control Flow
Key execution symbols are `callback`, `main`, `global2`, `sem`, `global`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `dispatch_async`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `../test.h`
- system/library include(s): `dispatch/dispatch.h`
- libdispatch/Blocks runtime
- lit RUN pipeline: %clang_tsan %s -o %t; %run %t 2>&1 | FileCheck %s --implicit-check-not='ThreadSanitizer'

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Depends on libdispatch and Blocks support; missing runtime features should be handled by lit gating.

## Test/Build Signals
- Directive summary: CHECK=2, RUN=2.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
