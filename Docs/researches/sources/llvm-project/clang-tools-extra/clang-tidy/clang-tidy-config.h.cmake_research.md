# Research: sources/llvm-project/clang-tools-extra/clang-tidy/clang-tidy-config.h.cmake

## Purpose
Provides the generated internal configuration header template for clang-tidy feature flags.

## Important APIs/data structures
Defines include-once guard `CLANG_TIDY_CONFIG_H` and CMake substitutions for `CLANG_TIDY_ENABLE_STATIC_ANALYZER` and `CLANG_TIDY_ENABLE_QUERY_BASED_CUSTOM_CHECKS`.

## Control flow
CMake configures `#cmakedefine01` lines into `0` or `1` macros; the guard emits an error if the generated header is included more than once.

## Dependencies
Depends on CMake configuration values and C/C++ preprocessor semantics.

## Integration points
Consumed by clang-tidy internals that need compile-time feature toggles; this listed file is a template, not the generated header.

## Risks
It is marked for internal use; including it from public headers or including the generated header repeatedly triggers the explicit guard error.

## Test/build signals
Configuration tests should verify both feature macros are emitted as numeric definitions in the generated config header.
