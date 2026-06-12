# Research: sources/llvm-project/libcxx/test/CMakeLists.txt

## Purpose
Configures the libc++ test suite, staged install targets, serialized lit parameters, optional benchmarks, and the `check-cxx` target.

## Important APIs/Data Structures
Important CMake variables include `LIBCXX_TESTING_INSTALL_PREFIX`, `libcxx_test_suite_install_targets`, `SERIALIZED_LIT_PARAMS`, and `_libcxx_benchmark_mode`. Commands include `add_custom_target`, `serialize_lit_*`, `configure_lit_site_cfg`, and `add_lit_testsuite`.

## Control Flow
The script adds tools, builds a list of install components, creates install targets and dependencies, serializes compiler/features/target/sanitizer parameters, optionally adds benchmarks, configures lit files, and registers `check-cxx`.

## Dependencies
Depends on `HandleLitArguments`, `AddLLVM`, libc++/ABI/unwind targets, test config templates, and optional benchmark subdirectory.

## Integration Points
This is the CMake-to-lit bridge for libc++ test execution.

## Risks
Incorrect serialized parameters can silently change lit features. Staged install layout and optional ABI/unwind dependencies must match the built runtime.

## Test/Build Signals
Signals include successful CMake configure, generated `lit.site.cfg`, `cxx-test-depends`, and `ninja check-cxx`.
