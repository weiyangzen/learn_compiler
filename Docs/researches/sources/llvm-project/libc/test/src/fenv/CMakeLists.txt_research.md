# Research: sources/llvm-project/libc/test/src/fenv/CMakeLists.txt

## Purpose
Registers the floating-point environment test suite and gates signal-raising tests for platforms where they are expected to work.

## Important APIs/Data Structures
Uses add_libc_unittest for normal fenv state tests and add_fp_unittest for tests that need floating-point exception helpers. The conditional excludes sanitizer, Windows, and Darwin builds from SIGFPE-oriented tests.

## Control Flow
CMake creates libc_fenv_unittests, adds rounding, exception status, env get/set, flags, update, clear, and enable tests, then conditionally adds enabled_exceptions_test and feholdexcept_test.

## Dependencies
Depends on fenv function targets, FPUtil fenv_impl, signal headers for exception tests, LibcFPTestHelpers, and LibcFPExceptionHelpers where needed.

## Integration Points
Integrates fenv coverage into the LLVM libc test graph and models platform limits directly in build registration.

## Risks
The conditional can hide exception-trap regressions on excluded platforms. Missing fenv_impl dependencies would break modular builds.

## Test/Build Signals
Build signal is all permitted fenv tests appearing under libc_fenv_unittests with helper libraries linked.
