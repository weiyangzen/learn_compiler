# Research: sources/llvm-project/compiler-rt/test/tsan/libdispatch/source-serial.c

## Purpose
exercises ThreadSanitizer handling of libdispatch queue, group, source, or I/O synchronization semantics in `source-serial.c`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Shared/static state includes `long global`, `long long interval_ms = 10`.
- Important runtime APIs exercised: `dispatch_semaphore`, `dispatch_source`, `read`, `signal`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `dispatch_semaphore`, `dispatch_source`, `read`, `signal`.

## Dependencies
- system/library include(s): `dispatch/dispatch.h`, `stdio.h`
- libdispatch/Blocks runtime
- lit RUN pipeline: %clang_tsan %s -o %t; %run %t 2>&1 | FileCheck %s --implicit-check-not='ThreadSanitizer'

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Depends on libdispatch and Blocks support; missing runtime features should be handled by lit gating.
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=3, CHECK-NOT=1, RUN=2.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
