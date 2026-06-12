# Research: sources/llvm-project/compiler-rt/test/xray/CMakeLists.txt
## Purpose
Defines the CMake-side lit test suite construction for compiler-rt XRay tests, including target architecture expansion, dependencies, and the `check-xray` entry point.

## Important APIs and Data Structures
- CMake variables/targets: `XRAY_LIT_SOURCE_DIR`, `CMAKE_CURRENT_SOURCE_DIR`, `XRAY_TESTSUITES`, `XRAY_FDR_TESTSUITES`, `XRAY_TEST_DEPS`, `SANITIZER_COMMON_LIT_TEST_DEPS`, `NOT`, `COMPILER_RT_STANDALONE_BUILD`, `AND`, `COMPILER_RT_BUILD_XRAY`, `APPEND`, `XRAY_TEST_ARCH`, `XRAY_SUPPORTED_ARCH`, `XRAY_TEST_TARGET_ARCH`, `... 10 more omitted for brevity.`.

## Control Flow
- CMake evaluates the file during compiler-rt configuration, builds lit site configurations, collects test suite paths, and registers the check target.

## Dependencies
- CMake commands/macros: `set`, `if`, `list`, `endif`, `foreach`, `string`, `get_test_cc_for_arch`, `configure_lit_site_cfg`, `endforeach`, `add_lit_testsuite`.

## Integration Points
- Integrates with XRay compiler instrumentation and runtime logging through `%clang_xray`, XRay attributes, and runtime options such as `XRAY_OPTIONS` or `__xray_default_options`.
- This is harness infrastructure: downstream tests depend on its substitutions, features, dependencies, or suite registration rather than calling it directly.

## Risks
- XRay tests are sensitive to architecture support, runtime logging paths, and symbolization/patching timing.
- Small configuration changes can have suite-wide impact because substitutions and feature names are consumed by many tests.

## Test and Build Signals
- No direct `RUN:` line is present; build/test signal comes from inclusion by adjacent tests or from lit/CMake loading this configuration.
