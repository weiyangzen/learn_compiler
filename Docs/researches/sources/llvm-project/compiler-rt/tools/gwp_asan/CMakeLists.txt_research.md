# Research: sources/llvm-project/compiler-rt/tools/gwp_asan/CMakeLists.txt

## Purpose
Defines optional GWP-ASan fuzzers for stack trace compression and options parsing.

## Important APIs/Data Structures
Uses `LLVM_USE_SANITIZE_COVERAGE`, `add_executable`, `target_compile_options`, fuzzer link flags, include directories, target properties, and conditional `add_dependencies`.

## Control Flow
When sanitizer coverage is enabled, it creates `stack_trace_compressor_fuzzer` and `options_parser_fuzzer`, links relevant library implementation files, applies libFuzzer flags, and attaches them to `gwp_asan` if present.

## Dependencies
Depends on GWP-ASan library sources under `../../lib/gwp_asan` and Clang/libFuzzer support for `-fsanitize=fuzzer-no-link` and `-fsanitize=fuzzer`.

## Integration Points
Integrates robustness fuzzing into compiler-rt's tools build.

## Risks
Targets are skipped entirely when `LLVM_USE_SANITIZE_COVERAGE` is false; compiler flag support is version-sensitive.

## Test/Build Signals
Build signals are the two fuzzer executables appearing in sanitizer-coverage-enabled builds.
