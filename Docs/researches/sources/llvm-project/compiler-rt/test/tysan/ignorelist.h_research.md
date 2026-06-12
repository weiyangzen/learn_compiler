# Research: sources/llvm-project/compiler-rt/test/tysan/ignorelist.h

## Purpose
Shared test support header used by the listed sanitizer tests. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <stdio.h>.
- Key functions/entry points: `typeViolationMultiFile`.
- Exercised APIs: stdio/libc calls.

## Control Flow
- Consumers include this header; helper declarations, macros, or inline utilities are then used by the individual tests at compile time.

## Dependencies
- Header dependencies are declared in the file itself: <stdio.h>.
- The file integrates with the TypeSanitizer lit configuration and `%clang_tysan` substitutions when `RUN` lines are present.

## Integration Points
- The test feeds compiler-rt TypeSanitizer instrumentation and runtime reporting for aliasing/type-layout cases.
- Runtime options or suppression/ignorelist files are part of the integration surface and affect whether diagnostics are emitted.

## Risks
- Type-aliasing checks depend on precise type metadata, object-offset tracking, and whether outlined instrumentation is enabled.

## Test/Build Signals
- No local `RUN` line; validation occurs through inclusion or suite-level build/test configuration.
