# Research: sources/llvm-project/libc/test/src/__support/CPP/CMakeLists.txt

## Purpose
Registers unit tests for libc's lightweight C++ support library.

## Important APIs/data structures
Uses `add_custom_target(libc-cpp-utils-tests)` and `add_libc_test` for algorithm, array, bit, bitset, cstddef, string_view, limits, mutex, integer sequence, atomic, stringstream, optional, tuple, scope, span, string, type traits, and simd tests.

## Control flow
Most tests are always registered; `atomic_test` is skipped for NVPTX, and `simd_test` is gated by `LIBC_COMPILER_HAS_EXT_VECTOR_TYPE`.

## Dependencies
Each test depends on its corresponding `libc.src.__support.CPP.*` target plus supporting headers like stdint proxy, big_int, or type-property macros.

## Integration points
Connects local C++ utility abstractions to the libc test suite without depending on the host C++ standard library implementation.

## Risks
Target-specific guards can leave atomics or SIMD untested in some builds.

## Test/build signals
Successful configuration creates `libc-cpp-utils-tests` and all eligible utility test targets.
