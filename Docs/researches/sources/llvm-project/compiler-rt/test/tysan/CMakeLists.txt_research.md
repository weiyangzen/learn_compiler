# Research: sources/llvm-project/compiler-rt/test/tysan/CMakeLists.txt

## Purpose
CMake configuration for sanitizer tests in this directory. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Key functions/entry points: `set`, `darwin_filter_host_archs`, `endif`, `endforeach`, `list`, `set_target_properties`.
- CMake commands: `set`, `if`, `darwin_filter_host_archs`, `endif`, `foreach`, `string`, `get_test_cc_for_arch`, `configure_lit_site_cfg`, `list`, `endforeach`, `add_lit_testsuite`, `set_target_properties`.
- Exercised APIs: TypeSanitizer aliasing cases.

## Control Flow
- The file is evaluated by CMake while configuring compiler-rt tests; it adds the suite-specific test directory and any prerequisites declared in the file.

## Dependencies
- The file integrates with the TypeSanitizer lit configuration and `%clang_tysan` substitutions when `RUN` lines are present.

## Integration Points
- The test feeds compiler-rt TypeSanitizer instrumentation and runtime reporting for aliasing/type-layout cases.
- CMake wires this directory into the compiler-rt test tree rather than executing a standalone binary.

## Risks
- Type-aliasing checks depend on precise type metadata, object-offset tracking, and whether outlined instrumentation is enabled.

## Test/Build Signals
- No local `RUN` line; validation occurs through inclusion or suite-level build/test configuration.
