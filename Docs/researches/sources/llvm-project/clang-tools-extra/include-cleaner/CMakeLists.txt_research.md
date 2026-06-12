# Research: sources/llvm-project/clang-tools-extra/include-cleaner/CMakeLists.txt

## Purpose
Top-level CMake entry point for the include-cleaner component.

## Important APIs/data structures
Uses `include_directories`, `add_subdirectory`, and the `CLANG_INCLUDE_TESTS` CMake option.

## Control flow
Adds the public include directory, always builds `lib` and `tool`, and conditionally adds regression/unit tests when clang include tests are enabled.

## Dependencies
Depends on the `include`, `lib`, `tool`, `test`, and `unittests` subdirectories.

## Integration points
Connects include-cleaner into the broader clang-tools-extra build.

## Risks
The top-level include directory affects all subtargets here. Test coverage can silently disappear if `CLANG_INCLUDE_TESTS` is disabled.

## Test/build signals
CMake configure and build of `clangIncludeCleaner` plus `clang-include-cleaner` validate the non-test path; `check-clang-include-cleaner` validates the test path.
