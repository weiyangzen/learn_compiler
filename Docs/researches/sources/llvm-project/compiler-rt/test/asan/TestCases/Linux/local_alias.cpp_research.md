# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/local_alias.cpp

## Purpose
Test that mixing instrumented and non-instrumented code doesn't lead to crash. Build two modules (one is instrumented, another is not) that have globals with same names. Check, that ASan doesn't crash with CHECK failure or false positive global-buffer-overflow due to sanitized library poisons globals from non-sanitized one.

## Important APIs/Data Structures
Primary local definitions: `foo`, `bar`, `main`. Compile-time roles or feature flags: `BUILD_INSTRUMENTED_DSO`, `BUILD_UNINSTRUMENTED_DSO`.

## Control Flow
Conditional compilation switches roles through `BUILD_INSTRUMENTED_DSO`, `BUILD_UNINSTRUMENTED_DSO`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `foo`, `bar`, `main`. FileCheck expects `global-buffer-overflow`.

## Dependencies
lit dependencies include `%clangxx_asan`, `%clangxx`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with shared library and dynamic loader integration, Linux-specific ASan runtime behavior, expected sanitizer report classification. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
6 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 6; first directive: `mkdir -p %t.dir && cd %t.dir`
