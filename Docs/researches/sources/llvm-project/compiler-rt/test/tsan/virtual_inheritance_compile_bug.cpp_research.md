# Research: sources/llvm-project/compiler-rt/test/tsan/virtual_inheritance_compile_bug.cpp

## Purpose
ThreadSanitizer regression test for sanitizer regression behavior captured by this focused lit test. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <stdio.h>.
- Key functions/entry points: `DDD`, `main`, `aaa`.
- Key types: `AAA`, `BBB`, `CCC`, `DDD`.
- Exercised APIs: stdio/libc calls, C++ object model, TypeSanitizer aliasing cases.

## Control Flow
- `main` executes the focused operations in a deterministic order and relies on lit/FileCheck to validate the resulting diagnostics or lack of diagnostics.
- The expected observable outcome is anchored by FileCheck text such as `OK`.

## Dependencies
- lit `RUN` lines invoke: `%clangxx_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s`
- Header dependencies are declared in the file itself: <stdio.h>.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.

## Risks
- The main risk is drift between the source-level scenario and sanitizer diagnostic wording or lit substitutions.

## Test/Build Signals
- 1 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include FileCheck patterns embedded in comments.
- Representative checks: `OK`.
- Build signal: compiled under TSan instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
