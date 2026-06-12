# Research: sources/llvm-project/libc/test/src/string/memory_utils/CMakeLists.txt

## Purpose
`sources/llvm-project/libc/test/src/string/memory_utils/CMakeLists.txt` declares the unit-test target for low-level string memory utility helpers and operation templates.

## Important APIs/Data Structures
The important CMake API is one `add_libc_test(utils_test ...)` call. It compiles `op_tests.cpp` and `utils_test.cpp`, applies `${LIBC_COMPILE_OPTIONS_NATIVE}`, links support targets for spans, arrays, OS/type/sanitizer macros, and `libc.src.string.memory_utils.memory_utils`, and marks the target `UNIT_TEST_ONLY`.

## Control Flow
Control flow is purely declarative: the file creates a test executable under `libc-string-tests`. A leading comment notes that the test currently uses too much memory to be hermetic.

## Dependencies
Dependencies are CMake variables from the libc build plus support targets for `stdint_proxy`, `CPP/array`, `CPP/cstddef`, `CPP/span`, OS/type/sanitizer properties, and the memory-utils implementation target.

## Integration Points
It integrates architecture-specific memory operation template tests and utility tests into the broader string suite while keeping them out of hermetic-only execution.

## Risks
Risks include high memory use, native compile options that may expose host-specific SIMD variants, and missing dependencies if `op_tests.cpp` starts including new operation headers.

## Test/Build Signals
Build signal: CMake creates `utils_test` as a unit-test-only target and compiles both source files with native options. Test signal: the combined operation and utility tests execute under `libc-string-tests`.
