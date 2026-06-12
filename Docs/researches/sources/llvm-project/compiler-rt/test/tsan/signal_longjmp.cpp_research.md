# Research: sources/llvm-project/compiler-rt/test/tsan/signal_longjmp.cpp

## Purpose
ThreadSanitizer regression test for signal-handler interactions, interrupted runtime calls, and sanitizer synchronization around POSIX signals. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <setjmp.h>, <signal.h>, <stdlib.h>, <stdio.h>, <sys/mman.h>.
- Key functions/entry points: `sigfault_handler`, `main`.
- Key types: `sigaction`.
- Shared/static state: `fault_expected`.
- Macros/constants: `SIGNAL_TO_HANDLE`, `MUST_FAULT`.
- Exercised APIs: POSIX signals, stdio/libc calls, TypeSanitizer aliasing cases.

## Control Flow
- `main` installs or manipulates signal handling, triggers the signal path, and checks whether sanitizer-visible accesses are reported or suppressed.
- Negative FileCheck patterns are part of the control contract: success requires avoiding extra sanitizer diagnostics beyond the expected ones.
- The expected observable outcome is anchored by FileCheck text such as `WARNING: ThreadSanitizer`, `DONE`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s`
- Header dependencies are declared in the file itself: <setjmp.h>, <signal.h>, <stdlib.h>, <stdio.h>, <sys/mman.h>.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.
- Platform/feature directives: XFAIL: target=powerpc64-unknown-linux-gnu{{.*}}.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.

## Risks
- Signal tests are sensitive to async-signal-safety, handler installation order, blocked masks, and platform-specific libc behavior.
- Negative checks are strict: unrelated sanitizer noise, changed diagnostic wording, or extra stack frames can fail the test.

## Test/Build Signals
- 1 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include WARNING: ThreadSanitizer.
- Representative checks: `WARNING: ThreadSanitizer`, `DONE`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
