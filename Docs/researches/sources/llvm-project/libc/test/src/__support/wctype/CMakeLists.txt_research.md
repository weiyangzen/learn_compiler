# Research: sources/llvm-project/libc/test/src/__support/wctype/CMakeLists.txt

## Purpose
Registers support tests for wide-character classification tables and Unicode case-conversion perfect hashes.

## Important APIs/Data Structures
Uses `add_custom_target` and `add_libc_test` for `wctype_perfect_hash_test` and `wctype_classification_utils_test`.

## Control Flow
Creates `libc-support-wctype-tests`, then adds the perfect-hash test with expanded constexpr step/operation limits and the classification-utils test with its property lookup dependency.

## Dependencies
Perfect hash test depends on lower-to-upper and upper-to-lower support maps. Classification test depends on stdint proxy and `wctype_classification_utils`.

## Integration Points
Connects generated or table-driven Unicode classification/conversion helpers to the libc support test suite.

## Risks
The perfect-hash data is constexpr-heavy, requiring compiler-specific flags. Without those options, otherwise valid code may fail at compile time.

## Test/Build Signals
CMake should emit two test targets; Clang and GCC builds should receive the appropriate constexpr evaluation limit option.
