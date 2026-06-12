# Research: sources/llvm-project/compiler-rt/test/tsan/race_on_mutex.c

## Purpose
ThreadSanitizer regression test for mutex ownership, lock-set reporting, destroyed-lock handling, or deadlock-detection behavior. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: "test.h".
- Key functions/entry points: `Thread2`, `Thread1`, `main`.
- Shared/static state: `Global`.
- Exercised APIs: pthread threading, pthread mutex/rwlock APIs, barrier helpers, stdio/libc calls.

## Control Flow
- `main` prepares shared state, starts one or more pthread workers, then joins or detaches them to make the sanitizer observe the intended interleaving.
- Worker/helper routines such as `Thread2`, `Thread1` perform the concurrent or callback-side accesses that form the core scenario.
- Locking calls bracket selected accesses so TSan can compare lock sets, detect misuse, or show mutex provenance in the report.
- Synchronization or timing calls shape the execution order without removing the intentionally tested race or lifetime condition.
- The expected observable outcome is anchored by FileCheck text such as `WARNING: ThreadSanitizer: data race`, `Atomic read of size 1 at {{.*}} by thread T2:`, `#0 pthread_mutex_lock`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tsan -O1 %s -o %t && %deflake %run %t | FileCheck %s`
- Header dependencies are declared in the file itself: "test.h".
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
- Representative checks: `WARNING: ThreadSanitizer: data race`, `Atomic read of size 1 at {{.*}} by thread T2:`, `#0 pthread_mutex_lock`, `#1 Thread2{{.*}} {{.*}}race_on_mutex.c:[[@LINE+1]]{{(:3)?}} ({{.*}})`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
