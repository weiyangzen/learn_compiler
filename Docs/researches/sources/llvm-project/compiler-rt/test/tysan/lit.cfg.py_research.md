# Research: sources/llvm-project/compiler-rt/test/tysan/lit.cfg.py

## Purpose
lit configuration that defines how this sanitizer test suite is discovered, compiled, and filtered. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Key functions/entry points: `getattr`, `get`, `list`, `join`, `dirname`, `append`, `quote`, `push_dynamic_library_lookup_path`.
- lit configuration objects: `config`, `config.substitutions`, `config.suffixes`.
- Exercised APIs: TypeSanitizer aliasing cases.

## Control Flow
- lit imports the configuration, sets suite names/substitutions/features, and then uses those settings to compile and execute matching test files.

## Dependencies
- The file integrates with the TypeSanitizer lit configuration and `%clang_tysan` substitutions when `RUN` lines are present.

## Integration Points
- The test feeds compiler-rt TypeSanitizer instrumentation and runtime reporting for aliasing/type-layout cases.
- lit configuration supplies substitutions, feature gates, suffixes, and environment setup consumed by the individual test files.

## Risks
- Type-aliasing checks depend on precise type metadata, object-offset tracking, and whether outlined instrumentation is enabled.

## Test/Build Signals
- No local `RUN` line; validation occurs through inclusion or suite-level build/test configuration.
- Build signal: compiled under TypeSanitizer instrumentation.
- Build signal: explicit `-fsanitize=` flags select the sanitizer behavior under test.
