# Research: sources/llvm-project/libunwind/test/CMakeLists.txt

## Purpose

This CMake file configures the libunwind lit test suite. It installs the runtime components into a temporary prefix, serializes test parameters for lit, generates the site configuration, and defines the `check-unwind` test target.

## Important APIs and Data Structures

Important CMake constructs include `pythonize_bool`, `LIBUNWIND_TESTING_INSTALL_PREFIX`, `libunwind_test_suite_install_targets`, `serialize_lit_string_param`, `serialize_lit_param`, `serialize_lit_params_list`, `configure_lit_site_cfg`, and `add_lit_testsuite`.

## Control Flow

CMake chooses required install components, adds per-component install targets, converts feature variables to Python booleans, serializes compiler/target/executor/sanitizer/test params, configures `cmake-bridge.cfg` and `lit.site.cfg`, then registers `check-unwind` with dependency on `unwind-test-depends`.

## Dependencies

It includes `AddLLVM` and `HandleLitArguments`, depends on CMake variables from the libunwind runtime build, and optionally depends on libcxx/libcxxabi install targets when those runtimes are enabled.

## Integration Points

The generated lit configuration is consumed by `llvm-lit` for every file in `libunwind/test`. The temporary install prefix ensures tests exercise installed headers and libraries rather than incidental build-tree products.

## Risks

Missing install components can make tests use stale or host libraries. Incorrect serialized target parameters can skip or miscompile platform-specific tests. Deprecated `LIBUNWIND_EXECUTOR` handling remains for compatibility and can mask newer parameter usage.

## Test and Build Signals

The main signal is successful generation and execution of `check-unwind`. CMake should create `lit.site.cfg`, install test-suite components, and run lit with the expected compiler, target triple, sanitizer, CET/GCS, EHABI, and threading settings.
