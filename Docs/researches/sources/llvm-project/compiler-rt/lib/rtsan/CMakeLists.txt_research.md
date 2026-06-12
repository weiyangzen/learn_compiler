# Research: sources/llvm-project/compiler-rt/lib/rtsan/CMakeLists.txt

## Purpose
Defines how the RealtimeSanitizer runtime is built, linked, and connected to its unit tests in compiler-rt.

## Important APIs/Data Structures
CMake variables include `RTSAN_CXX_SOURCES`, `RTSAN_PREINIT_SOURCES`, `RTSAN_HEADERS`, `RTSAN_CFLAGS`, `RTSAN_DYNAMIC_LIBS`, and `RTSAN_COMMON_RUNTIME_OBJECT_LIBS`. Build APIs include `add_compiler_rt_component`, `add_compiler_rt_object_libraries`, `add_compiler_rt_runtime`, and `add_subdirectory(tests)`.

## Control Flow
The file records RTSan source/header sets, applies sanitizer common flags and no-RTTI settings, builds `RTRtsan` object libraries for supported architectures, adds a non-Apple `RTRtsan_preinit` object library, assembles common sanitizer/interception object libraries, appends available platform libraries, and emits either a shared Apple runtime or static non-Apple runtime. Tests are added only when `COMPILER_RT_INCLUDE_TESTS` is enabled.

## Dependencies
Depends on compiler-rt CMake helper functions, sanitizer common build variables, supported architecture variables, interception and sanitizer common object libraries, and optional system libraries such as `dl`, `rt`, `m`, `pthread`, and `log`.

## Integration Points
Produces the `rtsan` compiler-rt component and the `clang_rt.rtsan` runtime consumed by `-fsanitize=realtime`. The object library list integrates RTSan with sanitizer_common, sanitizer coverage, symbolizer, and interception infrastructure.

## Risks
Apple and non-Apple runtime shape differs, especially preinit handling; missing object libraries can lead to unresolved sanitizer_common or interceptor symbols. Source/header lists must stay synchronized with runtime files. Link library availability is platform-dependent.

## Test/Build Signals
Successful `rtsan` component builds across `RTSAN_SUPPORTED_ARCH` are the direct signal. With tests enabled, `lib/rtsan/tests/CMakeLists.txt` should configure and build `RtsanUnitTests` for instrumented and non-instrumented test binaries.

