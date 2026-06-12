# Research: sources/llvm-project/compiler-rt/test/tsan/signal_malloc.cpp

## Purpose
ThreadSanitizer regression test for signal-handler interactions, interrupted runtime calls, and sanitizer synchronization around POSIX signals. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: "test.h", <signal.h>, <sys/types.h>.
- Key functions/entry points: `handler`, `main`.
- Key types: `sigaction`.
- Exercised APIs: POSIX signals, stdio/libc calls, TypeSanitizer aliasing cases.

## Control Flow
- `main` installs or manipulates signal handling, triggers the signal path, and checks whether sanitizer-visible accesses are reported or suppressed.
- Synchronization or timing calls shape the execution order without removing the intentionally tested race or lifetime condition.
- The expected observable outcome is anchored by FileCheck text such as `WARNING: ThreadSanitizer: signal-unsafe call inside of a signal`, `#0 malloc`, `#{{(1|2)}} handler(int, {{(__)?}}siginfo{{(_t)?}}*, void*) {{.*}}signal_malloc.c`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tsan -O1 %s -o %t && %deflake %run %t | FileCheck %s`
- Header dependencies are declared in the file itself: "test.h", <signal.h>, <sys/types.h>.
- The TSan helper header `test.h` supplies barrier helpers and sanitizer annotation declarations used by several tests in this group.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.

## Risks
- Concurrency timing can be flaky if ordering helpers are weakened; tests commonly use barriers, joins, or `%deflake` to stabilize reports.
- Signal tests are sensitive to async-signal-safety, handler installation order, blocked masks, and platform-specific libc behavior.

## Test/Build Signals
- 1 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include WARNING: ThreadSanitizer.
- Representative checks: `WARNING: ThreadSanitizer: signal-unsafe call inside of a signal`, `#0 malloc`, `#{{(1|2)}} handler(int, {{(__)?}}siginfo{{(_t)?}}*, void*) {{.*}}signal_malloc.cpp:[[@LINE+2]]`, `SUMMARY: ThreadSanitizer: signal-unsafe call inside of a signal{{.*}}handler`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
