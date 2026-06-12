# Research: sources/llvm-project/compiler-rt/test/tsan/stress.cpp

## Purpose
ThreadSanitizer regression test for sanitizer regression behavior captured by this focused lit test. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: "test.h", <fcntl.h>, <string.h>.
- Key functions/entry points: `SecondaryThread`, `Thread`, `main`.
- Shared/static state: `atomic`, `read_only`, `racy`, `fds`.
- Exercised APIs: pthread threading, stdio/libc calls.

## Control Flow
- `main` prepares shared state, starts one or more pthread workers, then joins or detaches them to make the sanitizer observe the intended interleaving.
- Worker/helper routines such as `SecondaryThread`, `Thread` perform the concurrent or callback-side accesses that form the core scenario.
- Synchronization or timing calls shape the execution order without removing the intentionally tested race or lifetime condition.
- The expected observable outcome is anchored by FileCheck text such as `ThreadSanitizer:`, `DONE`, `ThreadSanitizer: data race`.

## Dependencies
- lit `RUN` lines invoke: `%clangxx_tsan -O1 %s -o %t && %env_tsan_opts=flush_memory_ms=1:flush_symbolizer_ms=1:memory_limit_mb=1 %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-NORACE`; `%clangxx_tsan -O1 %s -DRACE=1 -o %t && %env_tsan_opts=suppress_equal_stacks=0 %deflake %run %t | FileCheck %s --check-prefix=CHECK-RACE`
- Header dependencies are declared in the file itself: "test.h", <fcntl.h>, <string.h>.
- The TSan helper header `test.h` supplies barrier helpers and sanitizer annotation declarations used by several tests in this group.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.
- Runtime options or suppression/ignorelist files are part of the integration surface and affect whether diagnostics are emitted.

## Risks
- Concurrency timing can be flaky if ordering helpers are weakened; tests commonly use barriers, joins, or `%deflake` to stabilize reports.

## Test/Build Signals
- 2 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include data race.
- Representative checks: `ThreadSanitizer:`, `DONE`, `ThreadSanitizer: data race`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
