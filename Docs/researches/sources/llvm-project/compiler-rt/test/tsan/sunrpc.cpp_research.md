# Research: sources/llvm-project/compiler-rt/test/tsan/sunrpc.cpp

## Purpose
ThreadSanitizer regression test for sanitizer regression behavior captured by this focused lit test. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <pthread.h>, <rpc/types.h>, <rpc/xdr.h>, <stdio.h>.
- Key functions/entry points: `thr`, `main`.
- Exercised APIs: pthread threading, stdio/libc calls.

## Control Flow
- `main` prepares shared state, starts one or more pthread workers, then joins or detaches them to make the sanitizer observe the intended interleaving.
- Worker/helper routines such as `thr` perform the concurrent or callback-side accesses that form the core scenario.
- The expected observable outcome is anchored by FileCheck text such as `DONE`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s`
- Header dependencies are declared in the file itself: <pthread.h>, <rpc/types.h>, <rpc/xdr.h>, <stdio.h>.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.
- Platform/feature directives: REQUIRES: sunrpc.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.

## Risks
- Concurrency timing can be flaky if ordering helpers are weakened; tests commonly use barriers, joins, or `%deflake` to stabilize reports.

## Test/Build Signals
- 1 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include FileCheck patterns embedded in comments.
- Representative checks: `DONE`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
