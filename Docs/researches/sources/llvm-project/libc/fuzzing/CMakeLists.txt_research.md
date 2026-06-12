# Research: sources/llvm-project/libc/fuzzing/CMakeLists.txt

## Purpose
Top-level CMake entry for LLVM libc fuzzing targets.

## Important APIs/data structures
Sets `CMAKE_CXX_FLAGS` to include `-fsanitize=fuzzer`, creates custom target `libc-fuzzer`, and adds subdirectories for `__support`, `math`, `stdlib`, `stdio`, and `string`.

## Control flow
CMake updates flags, creates the umbrella target, and descends into each fuzzing subdirectory. A TODO notes math fuzzing had been intended for re-enable work after header sorting, while the file currently adds it.

## Dependencies
Depends on compiler support for libFuzzer instrumentation and each subdirectory providing valid fuzzer CMake definitions.

## Integration points
Root of the libc fuzzing build graph; subdirectories register individual fuzz targets.

## Risks
Global mutation of `CMAKE_CXX_FLAGS` affects all targets under this scope. Fuzzer sanitizer support is compiler/toolchain dependent.

## Test/build signals
Configuring the fuzzing tree and building `libc-fuzzer` or individual fuzz targets validates integration.
