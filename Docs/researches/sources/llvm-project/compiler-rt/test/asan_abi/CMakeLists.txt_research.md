# Research: sources/llvm-project/compiler-rt/test/asan_abi/CMakeLists.txt

## Purpose
Configures CMake targets and lit suites for ASan ABI tests, building test dependencies and wiring them into compiler-rt test execution.

## Important APIs/Data Structures
- CMake commands/macros used include `set`, `macro`, `if`, `else`, `message`, `endif`, `endmacro`, `darwin_filter_host_archs`, `foreach`, `pythonize_bool`, `string`, `get_bits_for_arch`.

## Control Flow
CMake evaluates the file during compiler-rt configuration: it builds lists of test dependencies and target variants, configures lit site files or suites, and registers test targets for later `check-*` execution.

## Dependencies
- ASan ABI tests depend on the ASan ABI lit suite and compiler/runtime substitutions configured for interface-link validation.

## Integration Points
- The file integrates with the larger test build by registering suites/targets and configuring generated lit files, so downstream tests inherit its substitutions and feature probes.

## Risks
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.

## Test/Build Signals
- Build/test signal is structural: successful CMake/lit configuration or successful process exit is the expected result.
