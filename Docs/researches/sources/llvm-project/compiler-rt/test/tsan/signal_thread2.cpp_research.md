# Research: sources/llvm-project/compiler-rt/test/tsan/signal_thread2.cpp

## Purpose
ThreadSanitizer regression test for signal-handler interactions, interrupted runtime calls, and sanitizer synchronization around POSIX signals. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <errno.h>, <pthread.h>, <signal.h>, <stdio.h>, <stdlib.h>, <sys/time.h>, <sys/types.h>, <unistd.h>.
- Key functions/entry points: `handler`, `thr1`, `thr`, `main`.
- Key types: `sigaction`.
- Exercised APIs: pthread threading, POSIX signals, stdio/libc calls, TypeSanitizer aliasing cases.

## Control Flow
- `main` installs or manipulates signal handling, triggers the signal path, and checks whether sanitizer-visible accesses are reported or suppressed.
- Worker/helper routines such as `thr1`, `thr` perform the concurrent or callback-side accesses that form the core scenario.
- Synchronization or timing calls shape the execution order without removing the intentionally tested race or lifetime condition.
- Negative FileCheck patterns are part of the control contract: success requires avoiding extra sanitizer diagnostics beyond the expected ones.
- The expected observable outcome is anchored by FileCheck text such as `WARNING: ThreadSanitizer:`, `DONE`.

## Dependencies
- lit `RUN` lines invoke: `%clangxx_tsan %s -o %t && %run %t 2>&1 | FileCheck %s`
- Header dependencies are declared in the file itself: <errno.h>, <pthread.h>, <signal.h>, <stdio.h>, <stdlib.h>, <sys/time.h>, <sys/types.h>, <unistd.h>.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.
- Platform/feature directives: UNSUPPORTED: darwin, !compiler-rt-optimized && ppc.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.

## Risks
- Concurrency timing can be flaky if ordering helpers are weakened; tests commonly use barriers, joins, or `%deflake` to stabilize reports.
- Signal tests are sensitive to async-signal-safety, handler installation order, blocked masks, and platform-specific libc behavior.
- Negative checks are strict: unrelated sanitizer noise, changed diagnostic wording, or extra stack frames can fail the test.

## Test/Build Signals
- 1 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include WARNING: ThreadSanitizer.
- Representative checks: `WARNING: ThreadSanitizer:`, `DONE`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
