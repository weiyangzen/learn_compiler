# Research: sources/llvm-project/compiler-rt/test/tsan/printf-1.c

## Purpose
ThreadSanitizer regression test for sanitizer regression behavior captured by this focused lit test. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <stdio.h>.
- Key functions/entry points: `main`.
- Exercised APIs: stdio/libc calls.

## Control Flow
- `main` executes the focused operations in a deterministic order and relies on lit/FileCheck to validate the resulting diagnostics or lack of diagnostics.
- The expected observable outcome is anchored by FileCheck text such as `0 12 1.239 34`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tsan -O2 %s -o %t`; `%env_tsan_opts=check_printf=1 %run %t 2>&1 | FileCheck %s`; `%env_tsan_opts=check_printf=0 %run %t 2>&1 | FileCheck %s`; `%run %t 2>&1 | FileCheck %s`
- Header dependencies are declared in the file itself: <stdio.h>.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.
- Runtime options or suppression/ignorelist files are part of the integration surface and affect whether diagnostics are emitted.

## Risks
- The main risk is drift between the source-level scenario and sanitizer diagnostic wording or lit substitutions.

## Test/Build Signals
- 4 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include FileCheck patterns embedded in comments.
- Representative checks: `0 12 1.239 34`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
