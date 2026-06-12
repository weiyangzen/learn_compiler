# Research: sources/llvm-project/compiler-rt/lib/xray/tests/CMakeLists.txt

## Purpose

`xray/tests/CMakeLists.txt` configures XRay unit test support, test flags, architecture-specific runtime linkage, and test target registration.

## Important APIs and Data Structures

It declares the `XRayUnitTests` target, `XRAY_UNITTEST_CFLAGS`, helper functions `add_xray_lib()` and `get_xray_lib_for_arch()`, unit test link flags/libraries, test environment variables, and conditional inclusion of the `unit` subdirectory.

## Control Flow

CMake builds or references XRay runtime libraries for each supported test architecture, prepares compiler/link flags, configures lit test variables, and adds executable tests when the host can execute them.

## Dependencies

It depends on compiler-rt testing CMake helpers, `XRAY_SUPPORTED_ARCH`, sanitizer test compiler/link flags, GoogleTest support, and runtime targets from the parent XRay build.

## Integration Points

This file bridges the runtime build to compiler-rt's test infrastructure and drives the unit tests defined under `tests/unit`.

## Risks

Cross-compilation and non-executable targets require careful gating. Incorrect arch-to-runtime mapping causes tests to link against the wrong XRay library. Test flags must avoid instrumentation recursion or missing sanitizer-common symbols.

## Test and Build Signals

Build signals include `XRayUnitTests` and per-arch unit executables. Test signals are lit discovering/running XRay unit tests with correct runtime paths and environment.
