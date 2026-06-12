# Research: sources/llvm-project/compiler-rt/test/tsan/libdispatch/io-race.c

## Purpose
exercises ThreadSanitizer handling of libdispatch queue, group, source, or I/O synchronization semantics in `io-race.c`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `queue`, `sem`, `path`, `data`, `my_global`.
- Shared/static state includes `dispatch_queue_t queue`, `dispatch_data_t data`, `dispatch_semaphore_t sem`, `long my_global = 0`, `char buf[1000]`.
- Important runtime APIs exercised: `close`, `dispatch_io`, `dispatch_semaphore`, `read`, `signal`, `write`.

## Control Flow
Key execution symbols are `main`, `queue`, `sem`, `path`, `data`, `my_global`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `close`, `dispatch_io`, `dispatch_semaphore`, `read`, `signal`, `write`.

## Dependencies
- local include(s): `../test.h`
- system/library include(s): `dispatch/dispatch.h`
- libdispatch/Blocks runtime
- lit RUN pipeline: %clang_tsan %s -o %t; %deflake %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Depends on libdispatch and Blocks support; missing runtime features should be handled by lit gating.

## Test/Build Signals
- Directive summary: CHECK=5, RUN=2.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
