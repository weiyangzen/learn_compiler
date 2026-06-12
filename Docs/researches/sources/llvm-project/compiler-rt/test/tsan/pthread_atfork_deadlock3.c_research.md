# Research: sources/llvm-project/compiler-rt/test/tsan/pthread_atfork_deadlock3.c

## Purpose
ThreadSanitizer regression test for mutex ownership, lock-set reporting, destroyed-lock handling, or deadlock-detection behavior. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: "test.h", <errno.h>, <signal.h>, <string.h>, <sys/types.h>, <sys/wait.h>.
- Key functions/entry points: `worker`, `atfork`, `afterfork`, `afterfork_child`, `handler`, `main`.
- Key types: `sigaction`.
- Exercised APIs: pthread threading, barrier helpers, POSIX signals, process lifecycle APIs, stdio/libc calls, TypeSanitizer aliasing cases.

## Control Flow
- `main` installs or manipulates signal handling, triggers the signal path, and checks whether sanitizer-visible accesses are reported or suppressed.
- Worker/helper routines such as `worker` perform the concurrent or callback-side accesses that form the core scenario.
- Synchronization or timing calls shape the execution order without removing the intentionally tested race or lifetime condition.
- The expected observable outcome is anchored by FileCheck text such as `in atfork`, `in handler`, `ThreadSanitizer: data race`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tsan -O1 %s -o %t && %deflake %run %t > %t.out`; `FileCheck %s --check-prefixes=CHECK,PARENT --input-file %t.out`; `FileCheck %s --check-prefixes=CHECK,CHILD --input-file %t.out`
- Header dependencies are declared in the file itself: "test.h", <errno.h>, <signal.h>, <string.h>, <sys/types.h>, <sys/wait.h>.
- The TSan helper header `test.h` supplies barrier helpers and sanitizer annotation declarations used by several tests in this group.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.

## Risks
- Concurrency timing can be flaky if ordering helpers are weakened; tests commonly use barriers, joins, or `%deflake` to stabilize reports.
- Signal tests are sensitive to async-signal-safety, handler installation order, blocked masks, and platform-specific libc behavior.
- Process-lifecycle tests depend on libc and kernel semantics; sanitizer initialization/finalization paths can change observed output.

## Test/Build Signals
- 3 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include data race.
- Representative checks: `in atfork`, `in handler`, `ThreadSanitizer: data race`, `Write of size 8`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
