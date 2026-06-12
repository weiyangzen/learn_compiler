# Research: sources/llvm-project/compiler-rt/test/tsan/libdispatch/groups-stress.c

## Purpose
exercises ThreadSanitizer handling of libdispatch queue, group, source, or I/O synchronization semantics in `groups-stress.c`.

## Important APIs/Data Structures
- Declared/defined symbols: `notify_callback`, `main`.
- Important runtime APIs exercised: `dispatch_async`, `dispatch_group`, `read`.

## Control Flow
Key execution symbols are `notify_callback`, `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `dispatch_async`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- system/library include(s): `dispatch/dispatch.h`, `stdio.h`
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
