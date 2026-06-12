# Research: sources/llvm-project/libcxxabi/test/CMakeLists.txt

## Purpose
`test/CMakeLists.txt` configures the libc++abi lit test suite. It prepares a test-install tree that mirrors installed runtime layout, serializes CMake configuration into lit parameters, generates `lit.site.cfg`, and registers the `check-cxxabi` test target.

## Important APIs/Data Structures
The file uses CMake's `include(AddLLVM)` for `configure_lit_site_cfg` and `add_lit_testsuite`, plus `include(HandleLitArguments)` for lit parameter serialization helpers. It defines the local `pythonize_bool(var)` macro to convert CMake truth values into Python `True` or `False`.

Important variables include `LIBCXXABI_TESTING_INSTALL_PREFIX`, `libcxxabi_test_suite_install_targets`, `SERIALIZED_LIT_PARAMS`, `AUTO_GEN_COMMENT`, `LIBCXXABI_USE_LLVM_UNWINDER`, `LIBCXXABI_ENABLE_EXCEPTIONS`, `LIBCXXABI_ENABLE_ASSERTIONS`, `LLVM_USE_SANITIZER`, `CMAKE_CXX_COMPILER_TARGET`, `LLVM_DEFAULT_TARGET_TRIPLE`, `LIBCXXABI_TEST_PARAMS`, `LIBCXXABI_TEST_CONFIG`, and `CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
The script starts by selecting the install prefix for the fake test-suite installation and populating install targets for libc++ headers, libc++ library, modules, libc++abi headers, and libc++abi library. If the LLVM unwinder is enabled and target `unwind` exists, it adds unwind headers and the unwind library.

For each install target, it creates a `libcxxabi-test-suite-install-<target>` custom target that depends on the component and runs `cmake --install` with the test prefix and component name. Each install target becomes a dependency of `cxxabi-test-depends`.

The script then serializes lit parameters for the compiler, exception/assertion settings, experimental mode, sanitizer, target triple, and extra test parameters. It configures `cmake-bridge.cfg`, generates `lit.site.cfg` from the selected test config and `lit.cfg.py`, and finally registers `check-cxxabi` as a lit test suite depending on `cxxabi-test-depends`.

## Dependencies
This file depends on LLVM CMake modules `AddLLVM` and `HandleLitArguments`, on a `cxxabi-test-depends` target defined by the surrounding build, and on installable component targets such as `cxx-headers`, `cxx`, `cxx-modules`, `cxxabi-headers`, `cxxabi`, and optionally `unwind-headers` and `unwind`.

It also depends on template/config files under the test directory: `configs/cmake-bridge.cfg.in`, the path stored in `LIBCXXABI_TEST_CONFIG`, and `lit.cfg.py`.

## Integration Points
The main integration point is the build-system target `check-cxxabi`, which lets developers and CI run the libc++abi lit suite. The fake install tree integrates the tests with the same installed paths and rpath-like assumptions used by production installation.

Serialized lit parameters bridge CMake configuration into Python lit configuration. The test suite also integrates optional LLVM unwinder, sanitizer, target triple, exceptions, assertions, and arbitrary `LIBCXXABI_TEST_PARAMS` settings.

## Risks
Missing component targets or incorrect install components will make `check-cxxabi` fail before tests run. If serialized parameters drift from what `lit.cfg.py` expects, tests may run with wrong feature flags, target triple, exception mode, or sanitizer settings.

The fake install prefix improves realism but adds risk from stale or incomplete installed artifacts. Optional unwinder handling is conditional on both configuration and target existence, so build graph changes can silently alter what runtime is tested.

## Test/Build Signals
Build signals include successful generation of `cmake-bridge.cfg` and `lit.site.cfg`, creation of all `libcxxabi-test-suite-install-*` targets, and a `check-cxxabi` target that depends on `cxxabi-test-depends`.

Runtime test signals include `cmake --build <build-dir> --target check-cxxabi` installing the configured components into `LIBCXXABI_TESTING_INSTALL_PREFIX`, discovering libc++abi tests through lit, and running them with the serialized compiler, target, exception, assertion, sanitizer, and unwinder settings.
