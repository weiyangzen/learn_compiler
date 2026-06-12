# Research: sources/llvm-project/compiler-rt/test/tysan/ptr-float.c

## Purpose
TypeSanitizer regression test for type-aliasing instrumentation and TypeSanitizer diagnostic behavior. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Key functions/entry points: `zero_array`, `main`.
- Shared/static state: `P`.
- Exercised APIs: TypeSanitizer aliasing cases.

## Control Flow
- `main` executes the focused operations in a deterministic order and relies on lit/FileCheck to validate the resulting diagnostics or lack of diagnostics.
- The test deliberately reinterprets storage through incompatible pointer or aggregate types to exercise TypeSanitizer metadata checks.
- Negative FileCheck patterns are part of the control contract: success requires avoiding extra sanitizer diagnostics beyond the expected ones.
- The expected observable outcome is anchored by FileCheck text such as `ERROR: TypeSanitizer: type-aliasing-violation`, `WRITE of size 4 at {{.*}} with type float accesses an existing object of type p1`, `{{#0 0x.* in zero_array .*ptr-float.c:}}[[@LINE-3]]`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tysan -O0 %s -o %t && %run %t >%t.out 2>&1`; `FileCheck %s < %t.out`
- The file integrates with the TypeSanitizer lit configuration and `%clang_tysan` substitutions when `RUN` lines are present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt TypeSanitizer instrumentation and runtime reporting for aliasing/type-layout cases.

## Risks
- Concurrency timing can be flaky if ordering helpers are weakened; tests commonly use barriers, joins, or `%deflake` to stabilize reports.
- Negative checks are strict: unrelated sanitizer noise, changed diagnostic wording, or extra stack frames can fail the test.
- Type-aliasing checks depend on precise type metadata, object-offset tracking, and whether outlined instrumentation is enabled.

## Test/Build Signals
- 2 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include ERROR: TypeSanitizer.
- Representative checks: `ERROR: TypeSanitizer: type-aliasing-violation`, `WRITE of size 4 at {{.*}} with type float accesses an existing object of type p1 float`, `{{#0 0x.* in zero_array .*ptr-float.c:}}[[@LINE-3]]`.
- Build signal: compiled under TypeSanitizer instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
