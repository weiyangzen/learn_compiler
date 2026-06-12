# Research: sources/llvm-project/compiler-rt/test/tsan/libdispatch/sync-block-copy.cpp

## Purpose
exercises ThreadSanitizer handling of libdispatch queue, group, source, or I/O synchronization semantics in `sync-block-copy.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `printCopyCount`, `main`, `MyClass`.
- Shared/static state includes `static int copyCount`, `int MyClass::copyCount = 0`.
- Important runtime APIs exercised: `dispatch_sync`, `read`.

## Control Flow
Key execution symbols are `printCopyCount`, `main`, `MyClass`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `dispatch_sync`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- system/library include(s): `dispatch/dispatch.h`, `stdio.h`
- libdispatch/Blocks runtime
- lit RUN pipeline: %clangxx_tsan %s -o %t_no_tsan -fno-sanitize=thread; %clangxx_tsan %s -o %t_with_tsan; ...

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Depends on libdispatch and Blocks support; missing runtime features should be handled by lit gating.

## Test/Build Signals
- Directive summary: CHECK=5, RUN=4.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
