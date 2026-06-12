# Research: sources/llvm-project/compiler-rt/test/tsan/signal_recursive.cpp

## Purpose
ThreadSanitizer regression test for signal-handler interactions, interrupted runtime calls, and sanitizer synchronization around POSIX signals. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: "test.h", <semaphore.h>, <signal.h>, <errno.h>.
- Key functions/entry points: `SaveRegistersInStack`, `fail`, `GetCurrentSigSet`, `SuspendHandler`, `RestartHandler`, `WaitSem`, `StopWorld`, `StartWorld`, `CollectGarbage`, `Init`, `BusyThread`, `main`, `CheckSigBlocked`.
- Key types: `sigaction`.
- Shared/static state: `kSigRestart`, `g_thread_suspend_ack_sem`, `g_busy_thread_garbage_collected`.
- Exercised APIs: pthread threading, POSIX signals, stdio/libc calls, TypeSanitizer aliasing cases.

## Control Flow
- `main` installs or manipulates signal handling, triggers the signal path, and checks whether sanitizer-visible accesses are reported or suppressed.
- Worker/helper routines such as `StartWorld`, `BusyThread` perform the concurrent or callback-side accesses that form the core scenario.
- Synchronization or timing calls shape the execution order without removing the intentionally tested race or lifetime condition.
- Negative FileCheck patterns are part of the control contract: success requires avoiding extra sanitizer diagnostics beyond the expected ones.
- The expected observable outcome is anchored by FileCheck text such as `FAILED`, `ThreadSanitizer CHECK failed`, `WARNING: ThreadSanitizer:`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s`
- Header dependencies are declared in the file itself: "test.h", <semaphore.h>, <signal.h>, <errno.h>.
- The TSan helper header `test.h` supplies barrier helpers and sanitizer annotation declarations used by several tests in this group.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.
- Platform/feature directives: UNSUPPORTED: darwin.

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
- Representative checks: `FAILED`, `ThreadSanitizer CHECK failed`, `WARNING: ThreadSanitizer:`, `DONE`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
