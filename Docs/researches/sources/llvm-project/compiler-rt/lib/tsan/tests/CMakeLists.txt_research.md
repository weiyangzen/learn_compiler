# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/CMakeLists.txt

## Purpose
This CMake file defines the top-level ThreadSanitizer unit-test target and common compile/link configuration for RTL and unit subdirectories.

## Important APIs/data structures
It declares the `TsanUnitTests` custom target, `TSAN_UNITTEST_CFLAGS`, `TSAN_UNITTEST_LINK_FLAGS`, `TSAN_TEST_ARCH`, `TSAN_RTL_HEADERS`, `TSAN_DEPS`, and the `add_tsan_unittest` macro.

## Control flow
The file configures include paths and test flags, optionally adds debug-output and SSE4.2 flags, selects supported architectures, handles Apple-specific runtime object archives, and otherwise links tests with `-fsanitize=thread`. If tests can execute and the target is not Android, it adds `rtl` and `unit` subdirectories.

## Dependencies
It depends on compiler-rt CMake helpers such as `generate_compiler_rt_tests`, architecture lists, sanitizer test flags, GoogleTest flags/source, and TSan runtime targets.

## Integration points
Subdirectory CMake files call `add_tsan_unittest` to create `TsanRtlTest` and `TsanUnitTest`. The top-level target groups these generated tests under Compiler-RT Tests.

## Risks
Apple uses a custom static test runtime object archive, so object target names and weak symbol setup must track runtime changes. Non-Apple builds depend on the compiler accepting `-fsanitize=thread`. Android is excluded from executable test addition here.

## Test/build signals
CMake configuration should create `TsanUnitTests` and generated per-architecture test targets. Failures appear as missing runtime object targets, unsupported link flags, or missing gtest/compiler-rt helper variables.
