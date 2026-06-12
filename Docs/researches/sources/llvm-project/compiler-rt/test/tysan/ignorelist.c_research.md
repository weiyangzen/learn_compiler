# Research: sources/llvm-project/compiler-rt/test/tysan/ignorelist.c

## Purpose
TypeSanitizer regression test for type-aliasing instrumentation and TypeSanitizer diagnostic behavior. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: "ignorelist.h", <stdio.h>, <stdlib.h>.
- Key functions/entry points: `typeViolationIgnored`, `typeViolation`, `main`.
- Exercised APIs: stdio/libc calls, TypeSanitizer aliasing cases.

## Control Flow
- `main` executes the focused operations in a deterministic order and relies on lit/FileCheck to validate the resulting diagnostics or lack of diagnostics.
- The test deliberately reinterprets storage through incompatible pointer or aggregate types to exercise TypeSanitizer metadata checks.
- The expected observable outcome is anchored by FileCheck text such as `TypeSanitizer: type-aliasing-violation on address 0x{{.*}}`, `READ of size 4 at 0x{{.*}} with type int accesses an existing object of type flo`, `READ of size 4 at 0x{{.*}} with type float accesses an existing object of type i`.

## Dependencies
- lit `RUN` lines invoke: `%clang_tysan %s -o %t && %run %t 10 >%t.out.0 2>&1`; `FileCheck --check-prefixes=CHECK,CHECK-BOTH %s < %t.out.0`; `echo "fun:typeViolationignored" > %tmp`; `echo "src:*ignorelist.h" > %tmp` and 2 more command(s).
- Header dependencies are declared in the file itself: "ignorelist.h", <stdio.h>, <stdlib.h>.
- The file integrates with the TypeSanitizer lit configuration and `%clang_tysan` substitutions when `RUN` lines are present.

## Integration Points
- FileCheck patterns in comments define the external contract for sanitizer reports, stack frames, summaries, or absence of unwanted diagnostics.
- The test feeds compiler-rt TypeSanitizer instrumentation and runtime reporting for aliasing/type-layout cases.
- Runtime options or suppression/ignorelist files are part of the integration surface and affect whether diagnostics are emitted.

## Risks
- Type-aliasing checks depend on precise type metadata, object-offset tracking, and whether outlined instrumentation is enabled.

## Test/Build Signals
- 6 `RUN` command(s) define the build/execution matrix.
- Expected diagnostics/checks include FileCheck patterns embedded in comments.
- Representative checks: `TypeSanitizer: type-aliasing-violation on address 0x{{.*}}`, `READ of size 4 at 0x{{.*}} with type int accesses an existing object of type float`, `READ of size 4 at 0x{{.*}} with type float accesses an existing object of type int`.
- Build signal: compiled under TypeSanitizer instrumentation.
- Pass/fail is primarily determined by FileCheck matching standard output/error from the test binary.
