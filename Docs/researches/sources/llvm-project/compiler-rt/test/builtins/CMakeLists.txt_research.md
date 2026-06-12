# Research: sources/llvm-project/compiler-rt/test/builtins/CMakeLists.txt

## Purpose
Configures compiler-rt builtins tests, creating unit-test suites, target-specific feature availability, and lit invocations for runtime builtin validation.

## Important APIs/Data Structures
- CMake commands/macros used include `set`, `if`, `else`, `endif`, `configure_lit_site_cfg`, `include`, `list`, `pythonize_bool`, `darwin_filter_host_archs`, `foreach`, `string`, `get_test_cc_for_arch`.

## Control Flow
CMake evaluates the file during compiler-rt configuration: it builds lists of test dependencies and target variants, configures lit site files or suites, and registers test targets for later `check-*` execution.

## Dependencies
- Builtins tests depend on `%clang_builtins`, `%librt`, `%run`, compiler-rt builtin headers such as `int_lib.h`/`fp_test.h` when included, and target features emitted by the builtins CMake/lit configuration.

## Integration Points
- The file integrates with the larger test build by registering suites/targets and configuring generated lit files, so downstream tests inherit its substitutions and feature probes.

## Risks
- The primary risk is changing the test stimulus without updating the lit expectations, which could reduce coverage or make the test flaky.

## Test/Build Signals
- Build/test signal is structural: successful CMake/lit configuration or successful process exit is the expected result.
