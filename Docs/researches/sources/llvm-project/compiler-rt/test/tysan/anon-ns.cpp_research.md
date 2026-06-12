# Research: sources/llvm-project/compiler-rt/test/tysan/anon-ns.cpp

## Purpose
TypeSanitizer regression test for type-aliasing instrumentation and TypeSanitizer diagnostic behavior. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <iostream>.
- Key functions/entry points: `main`, `foo`, `fbyte`.
- Key types: `X`.
- Exercised APIs: TypeSanitizer aliasing cases.

## Control Flow
- `main` executes the focused operations in a deterministic order and relies on lit/FileCheck to validate the resulting diagnostics or lack of diagnostics.
- Negative FileCheck patterns are part of the control contract: success requires avoiding extra sanitizer diagnostics beyond the expected ones.
- The expected observable outcome is anchored by FileCheck text such as `ERROR: TypeSanitizer: type-aliasing-violation`, `WRITE of size 4 at {{.*}} with type int (in (anonymous namespace)::X at offset 4`, `{{#0 0x.* in foo\(void\*, int\) .*anon-ns.cpp:}}[[@LINE-3]]`.

## Dependencies
- lit `RUN` lines invoke: `%clangxx_tysan -O0 %s -c -o %t.o`; `%clangxx_tysan -O0 %s -DPMAIN -c -o %tm.o`; `%clangxx_tysan -O0 %t.o %tm.o -o %t`; `%run %t >%t.out 2>&1` and 1 more command(s).
- Header dependencies are declared in the file itself: <iostream>.
- The file integrates with the TypeSanitizer lit configuration and `%clang_tysan` substitutions when `RUN` lines are present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt TypeSanitizer instrumentation and runtime reporting for aliasing/type-layout cases.

## Risks
- Negative checks are strict: unrelated sanitizer noise, changed diagnostic wording, or extra stack frames can fail the test.
- Type-aliasing checks depend on precise type metadata, object-offset tracking, and whether outlined instrumentation is enabled.

## Test/Build Signals
- 5 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include ERROR: TypeSanitizer.
- Representative checks: `ERROR: TypeSanitizer: type-aliasing-violation`, `WRITE of size 4 at {{.*}} with type int (in (anonymous namespace)::X at offset 4) accesses an existi`, `{{#0 0x.* in foo\(void\*, int\) .*anon-ns.cpp:}}[[@LINE-3]]`.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
