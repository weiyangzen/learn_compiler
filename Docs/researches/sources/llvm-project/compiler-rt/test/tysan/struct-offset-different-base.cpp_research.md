# Research: sources/llvm-project/compiler-rt/test/tysan/struct-offset-different-base.cpp

## Purpose
TypeSanitizer regression test for type-aliasing instrumentation and TypeSanitizer diagnostic behavior. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <stdio.h>.
- Key functions/entry points: `init_inner1`, `init_inner2`, `main`.
- Key types: `inner1`, `inner2`, `outer`.
- Exercised APIs: stdio/libc calls, TypeSanitizer aliasing cases.

## Control Flow
- `main` executes the focused operations in a deterministic order and relies on lit/FileCheck to validate the resulting diagnostics or lack of diagnostics.
- Negative FileCheck patterns are part of the control contract: success requires avoiding extra sanitizer diagnostics beyond the expected ones.
- The expected observable outcome is anchored by FileCheck text such as `Accessed value 1 is 200`, `Accessed value 2 is 400`, `Accessed value 3 is 413.0`.

## Dependencies
- lit `RUN` lines invoke: `%clangxx_tysan -O0 %s -o %t && %run %t >%t.out 2>&1`; `FileCheck %s --implicit-check-not ERROR < %t.out`
- Header dependencies are declared in the file itself: <stdio.h>.
- The file integrates with the TypeSanitizer lit configuration and `%clang_tysan` substitutions when `RUN` lines are present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt TypeSanitizer instrumentation and runtime reporting for aliasing/type-layout cases.

## Risks
- Negative checks are strict: unrelated sanitizer noise, changed diagnostic wording, or extra stack frames can fail the test.
- Type-aliasing checks depend on precise type metadata, object-offset tracking, and whether outlined instrumentation is enabled.

## Test/Build Signals
- 2 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include FileCheck patterns embedded in comments.
- Representative checks: `Accessed value 1 is 200`, `Accessed value 2 is 400`, `Accessed value 3 is 413.0`.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
