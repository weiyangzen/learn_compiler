# Research: sources/llvm-project/compiler-rt/test/tsan/static_init5.cpp

## Purpose
ThreadSanitizer regression test for C++ static initialization synchronization and reporting. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <pthread.h>, <stdlib.h>, <stdio.h>, <sched.h>.
- Key functions/entry points: `AsyncInit`, `CreateCache`, `Thread1`, `main`, `Cache`.
- Key types: `Cache`.
- Exercised APIs: pthread threading, stdio/libc calls, TypeSanitizer aliasing cases.

## Control Flow
- `main` prepares shared state, starts one or more pthread workers, then joins or detaches them to make the sanitizer observe the intended interleaving.
- Worker/helper routines such as `Thread1` perform the concurrent or callback-side accesses that form the core scenario.
- Negative FileCheck patterns are part of the control contract: success requires avoiding extra sanitizer diagnostics beyond the expected ones.
- The expected observable outcome is anchored by FileCheck text such as `WARNING: ThreadSanitizer: data race`.

## Dependencies
- lit `RUN` lines invoke: `%clangxx_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s`
- Header dependencies are declared in the file itself: <pthread.h>, <stdlib.h>, <stdio.h>, <sched.h>.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.

## Risks
- Concurrency timing can be flaky if ordering helpers are weakened; tests commonly use barriers, joins, or `%deflake` to stabilize reports.
- Negative checks are strict: unrelated sanitizer noise, changed diagnostic wording, or extra stack frames can fail the test.

## Test/Build Signals
- 1 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include WARNING: ThreadSanitizer, data race.
- Representative checks: `WARNING: ThreadSanitizer: data race`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
