# Research: sources/llvm-project/compiler-rt/test/tysan/basic.c

## Purpose
TypeSanitizer regression test for type-aliasing instrumentation and TypeSanitizer diagnostic behavior. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <stdio.h>, <stdlib.h>, <string.h>.
- Key functions/entry points: `add_flt`, `main`.
- Exercised APIs: stdio/libc calls, TypeSanitizer aliasing cases.

## Control Flow
- `main` executes the focused operations in a deterministic order and relies on lit/FileCheck to validate the resulting diagnostics or lack of diagnostics.
- The test deliberately reinterprets storage through incompatible pointer or aggregate types to exercise TypeSanitizer metadata checks.
- Negative FileCheck patterns are part of the control contract: success requires avoiding extra sanitizer diagnostics beyond the expected ones.
- The expected observable outcome is anchored by FileCheck text such as `ERROR: TypeSanitizer: type-aliasing-violation`, `READ of size 4 at {{.*}} with type float accesses an existing object of type int`, `{{#0 0x.* in add_flt .*basic.c:}}[[@LINE-3]]`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tysan -O0 -mllvm -tysan-outline-instrumentation=false %s -o %t && %run %t 10 >%t.out.0 2>&1`; `FileCheck %s < %t.out.0`; `%clang_tysan -O2 -mllvm -tysan-outline-instrumentation=false %s -o %t && %run %t 10 >%t.out 2>&1`; `FileCheck %s < %t.out` and 4 more command(s).
- Header dependencies are declared in the file itself: <stdio.h>, <stdlib.h>, <string.h>.
- The file integrates with the TypeSanitizer lit configuration and `%clang_tysan` substitutions when `RUN` lines are present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt TypeSanitizer instrumentation and runtime reporting for aliasing/type-layout cases.

## Risks
- Negative checks are strict: unrelated sanitizer noise, changed diagnostic wording, or extra stack frames can fail the test.
- Type-aliasing checks depend on precise type metadata, object-offset tracking, and whether outlined instrumentation is enabled.

## Test/Build Signals
- 8 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include ERROR: TypeSanitizer.
- Representative checks: `ERROR: TypeSanitizer: type-aliasing-violation`, `READ of size 4 at {{.*}} with type float accesses an existing object of type int`, `{{#0 0x.* in add_flt .*basic.c:}}[[@LINE-3]]`, `WRITE of size 4 at {{.*}} with type float accesses an existing object of type int`.
- Build signal: compiled under TypeSanitizer instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
