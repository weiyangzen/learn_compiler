# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/fuzz/CMakeLists.txt

## Purpose
This CMake file wires Scudo fuzz targets into builds that enable sanitizer coverage.

## Important APIs/data structures
Inside `if (LLVM_USE_SANITIZE_COVERAGE)`, it creates fuzz executables for `get_error_info_fuzzer.cpp` and `allocator_fuzzer.cpp`, applies `-fsanitize=fuzzer` compile and link flags, sets the folder to `Fuzzers`, and adds include directories for the standalone and public include paths.

## Control flow
CMake conditionally adds targets only when sanitizer coverage is enabled. Each target is configured with libFuzzer instrumentation and local include paths.

## Dependencies
It depends on LLVM’s `LLVM_USE_SANITIZE_COVERAGE` setting, libFuzzer support, and the local Scudo headers.

## Integration points
The fuzzer sources directly instantiate allocator code and crash-diagnostic logic from `combined.h`. Build-system integration lets continuous fuzzing exercise allocator behavior and error-info parsing.

## Risks
The second executable call is named `get_error_info_fuzzer` while its source is `allocator_fuzzer.cpp`, yet subsequent properties refer to `allocator_fuzzer`; this appears inconsistent and could break target creation or configuration. Fuzzer builds are skipped entirely without sanitizer coverage.

## Test/build signals
A CMake configure/build with `LLVM_USE_SANITIZE_COVERAGE` enabled should create both fuzz targets successfully. Target-name mismatches are the most direct build signal.
