# Research: sources/llvm-project/compiler-rt/test/tsan/libdispatch/io.c

## Purpose
exercises ThreadSanitizer handling of libdispatch queue, group, source, or I/O synchronization semantics in `io.c`.

## Important APIs/Data Structures
- Declared/defined symbols: `test_dispatch_io_write`, `test_dispatch_write`, `test_dispatch_io_read`, `test_dispatch_read`, `main`, `queue`, `sem`, `path`, `data`.
- Shared/static state includes `dispatch_queue_t queue`, `dispatch_data_t data`, `dispatch_semaphore_t sem`, `long my_global = 0`, `char buf[1000]`.
- Important runtime APIs exercised: `close`, `dispatch_async`, `dispatch_io`, `dispatch_semaphore`, `read`, `signal`, `write`.

## Control Flow
Key execution symbols are `test_dispatch_io_write`, `test_dispatch_write`, `test_dispatch_io_read`, `test_dispatch_read`, `main`, `queue`, `sem`, `path`, `data`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `dispatch_async`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- system/library include(s): `dispatch/dispatch.h`, `stdio.h`, `stdlib.h`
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
