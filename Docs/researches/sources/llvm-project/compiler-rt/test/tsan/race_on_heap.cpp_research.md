# Research: sources/llvm-project/compiler-rt/test/tsan/race_on_heap.cpp

## Purpose
ThreadSanitizer regression test for thread creation, memory races, stack/TLS lifetime, or thread metadata reporting. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <pthread.h>, <stdlib.h>, <stdio.h>, "test.h".
- Key functions/entry points: `Thread1`, `Thread2`, `alloc`, `AllocThread`, `main`.
- Exercised APIs: pthread threading, stdio/libc calls.

## Control Flow
- `main` prepares shared state, starts one or more pthread workers, then joins or detaches them to make the sanitizer observe the intended interleaving.
- Worker/helper routines such as `Thread1`, `Thread2`, `AllocThread` perform the concurrent or callback-side accesses that form the core scenario.
- The expected observable outcome is anchored by FileCheck text such as `addr=[[ADDR:0x[0-9,a-f]+]]`, `WARNING: ThreadSanitizer: data race`, `Location is heap block of size 99 at [[ADDR]] allocated by thread T1:`.

## Dependencies
- lit `RUN` lines invoke: `%clangxx_tsan -O1 %s -o %t && %deflake %run %t | FileCheck %s`
- Header dependencies are declared in the file itself: <pthread.h>, <stdlib.h>, <stdio.h>, "test.h".
- The TSan helper header `test.h` supplies barrier helpers and sanitizer annotation declarations used by several tests in this group.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.

## Risks
- Concurrency timing can be flaky if ordering helpers are weakened; tests commonly use barriers, joins, or `%deflake` to stabilize reports.

## Test/Build Signals
- 1 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include WARNING: ThreadSanitizer, data race.
- Representative checks: `addr=[[ADDR:0x[0-9,a-f]+]]`, `WARNING: ThreadSanitizer: data race`, `Location is heap block of size 99 at [[ADDR]] allocated by thread T1:`, `#0 malloc`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
