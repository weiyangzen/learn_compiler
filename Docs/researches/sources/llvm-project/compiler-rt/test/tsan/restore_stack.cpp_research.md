# Research: sources/llvm-project/compiler-rt/test/tsan/restore_stack.cpp

## Purpose
ThreadSanitizer regression test for thread creation, memory races, stack/TLS lifetime, or thread metadata reporting. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: "test.h".
- Key functions/entry points: `foo`, `Thread`, `main`.
- Shared/static state: `x`, `kSize`, `data`.
- Exercised APIs: pthread threading, barrier helpers, TSan annotations, stdio/libc calls.

## Control Flow
- `main` prepares shared state, starts one or more pthread workers, then joins or detaches them to make the sanitizer observe the intended interleaving.
- Worker/helper routines such as `Thread` perform the concurrent or callback-side accesses that form the core scenario.
- Synchronization or timing calls shape the execution order without removing the intentionally tested race or lifetime condition.
- Negative FileCheck patterns are part of the control contract: success requires avoiding extra sanitizer diagnostics beyond the expected ones.
- The expected observable outcome is anchored by FileCheck text such as `WARNING: ThreadSanitizer: data race`, `__tsan_thread_start_func`, `#3 Thread`.

## Dependencies
- lit `RUN` lines invoke: `%clangxx_tsan -O1 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- Header dependencies are declared in the file itself: "test.h".
- The TSan helper header `test.h` supplies barrier helpers and sanitizer annotation declarations used by several tests in this group.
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
- Representative checks: `WARNING: ThreadSanitizer: data race`, `__tsan_thread_start_func`, `#3 Thread`, `DONE`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
