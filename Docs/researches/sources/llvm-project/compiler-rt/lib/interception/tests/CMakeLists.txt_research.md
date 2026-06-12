# Research: sources/llvm-project/compiler-rt/lib/interception/tests/CMakeLists.txt

## Purpose

`interception/tests/CMakeLists.txt` configures compiler-rt interception unit tests. It builds architecture-specific test binaries against the just-built `RTInterception` objects.

## Important APIs and Data Structures

The file defines `INTERCEPTION_UNITTEST_SUPPORTED_ARCH`, `INTERCEPTION_UNITTESTS`, common compile/link flags, `add_interceptor_lib`, `get_interception_lib_for_arch`, `InterceptionUnitTests`, and `add_interception_tests_for_arch`.

## Control Flow

CMake filters supported architectures, sets test flags, adds platform link libraries such as `dl`, `rt`, and `pthread` when available, creates static libraries from `RTInterception` object files, and generates tests for each supported architecture when tests can execute and the target is not Android or Apple.

## Dependencies

It depends on `CompilerRTCompile`, compiler-rt unit-test flags, GoogleTest sources and flags, sanitizer test C++ flags, supported architecture detection, and the `RTInterception` object libraries.

## Integration Points

The parent interception CMake file includes this directory when compiler-rt tests are enabled. The generated `Interception-<arch>-Test` binaries exercise Linux and Windows interception behavior.

## Risks

Tests are limited to selected architectures and skipped for Android/Apple in this path. Link flags are platform-specific; missing `-ldl`, `-pthread`, or MSVC runtime flags can produce misleading build failures.

## Test/Build Signals

Signals include creation of `InterceptionUnitTests`, arch-specific static test libraries, and generated test binaries with the expected runtime object dependencies.
