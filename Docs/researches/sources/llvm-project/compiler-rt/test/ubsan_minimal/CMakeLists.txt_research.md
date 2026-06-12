# Research: sources/llvm-project/compiler-rt/test/ubsan_minimal/CMakeLists.txt
## Purpose
Defines the CMake-side lit test suite construction for this compiler-rt test area.

## Important APIs and Data Structures
- CMake variables/targets: `UBSAN_LIT_TESTS_DIR`, `CMAKE_CURRENT_SOURCE_DIR`, `UBSAN_TEST_ARCH`, `UBSAN_SUPPORTED_ARCH`, `APPLE`, `UBSAN_TESTSUITES`, `UBSAN_TEST_DEPS`, `SANITIZER_COMMON_LIT_TEST_DEPS`, `APPEND`, `UBSAN_TEST_TARGET_ARCH`, `TOLOWER`, `OS_NAME`, `UBSAN_TEST_CONFIG_SUFFIX`, `UBSAN_TEST_TARGET_CC`, `... 13 more omitted for brevity.`.

## Control Flow
- CMake evaluates the file during compiler-rt configuration, builds lit site configurations, collects test suite paths, and registers the check target.

## Dependencies
- CMake commands/macros: `set`, `if`, `darwin_filter_host_archs`, `endif`, `list`, `foreach`, `string`, `get_test_cc_for_arch`, `elseif`, `else`, `pythonize_bool`, `configure_lit_site_cfg`, `... 2 more omitted for brevity.`.

## Integration Points
- Integrates with the minimal UBSan runtime suite, where diagnostics are intentionally terse and often matched by handler/type names rather than full rich reports.
- This is harness infrastructure: downstream tests depend on its substitutions, features, dependencies, or suite registration rather than calling it directly.

## Risks
- Small configuration changes can have suite-wide impact because substitutions and feature names are consumed by many tests.

## Test and Build Signals
- No direct `RUN:` line is present; build/test signal comes from inclusion by adjacent tests or from lit/CMake loading this configuration.
