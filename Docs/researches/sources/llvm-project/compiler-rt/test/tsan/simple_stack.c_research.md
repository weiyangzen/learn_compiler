# Research: sources/llvm-project/compiler-rt/test/tsan/simple_stack.c

## Purpose
ThreadSanitizer regression test for thread creation, memory races, stack/TLS lifetime, or thread metadata reporting. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: "test.h".
- Key functions/entry points: `foo1`, `bar1`, `foo2`, `bar2`, `Thread1`, `Thread2`, `StartThread`, `main`.
- Exercised APIs: pthread threading, barrier helpers, stdio/libc calls.

## Control Flow
- `main` prepares shared state, starts one or more pthread workers, then joins or detaches them to make the sanitizer observe the intended interleaving.
- Worker/helper routines such as `Thread1`, `Thread2`, `StartThread` perform the concurrent or callback-side accesses that form the core scenario.
- Synchronization or timing calls shape the execution order without removing the intentionally tested race or lifetime condition.
- The expected observable outcome is anchored by FileCheck text such as `WARNING: ThreadSanitizer: data race`, `Write of size 4 at {{.*}} by thread T1:`, `#0 foo1{{.*}} {{.*}}simple_stack.c:6{{(:10)?}} ({{.*}})`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tsan -O1 %s -o %t && %deflake %run %t 2>&1 | FileCheck %s`; `%clangxx_tsan -O1 %s -o %t -fno-sanitize-thread-func-entry-exit && %deflake %run %t 2>&1 \`; `| FileCheck --check-prefix=CHECK-FUNC-ENTRY-EXIT-OFF %s`; `%clangxx_tsan -O1 %s -o %t -mllvm -tsan-instrument-func-entry-exit=0 && %deflake %run %t 2>&1 \` and 1 more command(s).
- Header dependencies are declared in the file itself: "test.h".
- The TSan helper header `test.h` supplies barrier helpers and sanitizer annotation declarations used by several tests in this group.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.

## Risks
- Concurrency timing can be flaky if ordering helpers are weakened; tests commonly use barriers, joins, or `%deflake` to stabilize reports.

## Test/Build Signals
- 5 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include WARNING: ThreadSanitizer, data race.
- Representative checks: `WARNING: ThreadSanitizer: data race`, `Write of size 4 at {{.*}} by thread T1:`, `#0 foo1{{.*}} {{.*}}simple_stack.c:6{{(:10)?}} ({{.*}})`, `#1 bar1{{.*}} {{.*}}simple_stack.c:11{{(:3)?}} ({{.*}})`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
