# Research: sources/llvm-project/compiler-rt/lib/rtsan/tests/CMakeLists.txt

## Purpose
Configures RTSan unit tests, including instrumented sanitizer tests and non-instrumented runtime-unit tests.

## Important APIs/Data Structures
Defines `RTSAN_UNITTEST_CFLAGS`, `RTSAN_INST_TEST_SOURCES`, `RTSAN_NOINST_TEST_SOURCES`, `RTSAN_UNITTEST_HEADERS`, `RTSAN_UNITTEST_LINK_FLAGS`, `RTSAN_TEST_ARCH`, and per-arch runtime library `RTRtsanTest.<arch>`. Uses `generate_compiler_rt_tests` and `add_custom_target(RtsanUnitTests)`.

## Control Flow
The file assembles CFLAGS and link flags, appends atomic/system libraries when available, handles Apple weak symbol/link flags, filters Apple host archs, and for each test arch creates instrumented tests with `-fsanitize=realtime`, optional glibc `_FILE_OFFSET_BITS=64` variants, a static test runtime from RTSan and sanitizer_common object libraries, and non-instrumented tests linked against that runtime.

## Dependencies
Depends on compiler-rt test helpers, gtest/gmock sources, sanitizer test flags/libraries, RTSan runtime target, sanitizer_common/interception object libraries, and platform/library feature checks.

## Integration Points
Included from `lib/rtsan/CMakeLists.txt` when tests are enabled. It connects source files under `lib/rtsan/tests` to the compiler-rt test target `RtsanUnitTests`.

## Risks
The instrumented and non-instrumented test sets intentionally differ; moving a test to the wrong list can hide compiler instrumentation or runtime-only failures. `_FILE_OFFSET_BITS=64` variants only build on glibc. The test runtime object list differs between Apple and non-Apple and must track runtime dependencies.

## Test/Build Signals
Configuring and building `RtsanUnitTests` for each `RTSAN_SUPPORTED_ARCH` is the direct signal. Running the generated `Rtsan-<arch>-Test`, `Rtsan-<arch>-FileOffset64-Test`, and `Rtsan-<arch>-NoInstTest` binaries validates the setup.

