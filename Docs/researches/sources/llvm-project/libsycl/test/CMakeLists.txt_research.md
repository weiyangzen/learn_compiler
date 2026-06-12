# Research: sources/llvm-project/libsycl/test/CMakeLists.txt

## Purpose
This CMake file configures the libsycl lit test suite and defines the `check-sycl` target.

## Important APIs/Data Structures
It sets `LIBSYCL_CXX_COMPILER`, cache variable `LIBSYCL_TEST_COMPILER_OPTIONS`, configures `lit.site.cfg.py`, defines `LIBSYCL_TEST_DEPS`, and calls `add_lit_testsuite(check-sycl ...)`.

## Control Flow
During CMake configuration, it generates the site-specific lit configuration. The `check-sycl` target runs tests from the build directory and depends on the libsycl toolchain plus FileCheck and not.

## Dependencies
The file depends on LLVM CMake lit helpers, `lit.site.cfg.py.in`, `lit.cfg.py`, `${LLVM_BINARY_DIR}/bin/clang++`, and the listed test dependencies.

## Integration Points
This is the build-system entry for tests such as `basic/platform_get_devices.cpp` and `usm/alloc_functions.cpp`.

## Risks
Compiler path is fixed to the LLVM build tree clang++, so standalone or nonstandard builds need the expected LLVM layout. `EXCLUDE_FROM_CHECK_ALL` means tests do not run as part of a broader check-all target unless explicitly wired elsewhere.

## Test/Build Signals
Successful CMake configuration and a runnable `check-sycl` target are the primary signals. Lit failures then reflect runtime/device availability and test behavior.
