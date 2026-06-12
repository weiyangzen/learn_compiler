# Research: sources/llvm-project/libc/utils/hdrgen/CMakeLists.txt

## Purpose
CMake build configuration for the hdrgen component.

## Important APIs/Data Structures
- CMake commands: `if`, `enable_testing`, `set`, `add_test`, `add_custom_target`, `message`, `endif`.
- CMake variables: `HDRGEN_TESTS_DIR`, `TEST_OUTPUT_DIR`.

## Control Flow
CMake evaluates the file during configuration, sets variables, conditionally discovers tools/options, and registers targets or tests for later build execution.

## Dependencies
- CMake-level dependencies and variables: `HDRGEN_TESTS_DIR`, `TEST_OUTPUT_DIR`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
CMake conditionals can silently alter build coverage across configurations. Tool, target, or variable name changes should be validated in a fresh configure/build.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
