# Research: sources/llvm-project/compiler-rt/lib/interception/CMakeLists.txt

## Purpose

`interception/CMakeLists.txt` builds compiler-rt's runtime interception helper library and optionally its unit tests. It centralizes source, header, and compiler-flag configuration for platform-specific interception support.

## Important APIs and Data Structures

The file defines `INTERCEPTION_SOURCES`, `INTERCEPTION_HEADERS`, and `INTERCEPTION_CFLAGS`. It calls `add_compiler_rt_object_libraries(RTInterception ...)` and conditionally `add_subdirectory(tests)`.

## Control Flow

CMake collects the AIX, Linux, macOS, Windows, and type-test sources, configures flags with RTTI disabled, applies MSVC-specific runtime and warning settings, and emits per-OS/per-architecture object libraries. If `COMPILER_RT_INCLUDE_TESTS` is enabled, it descends into `tests`.

## Dependencies

The build depends on compiler-rt CMake macros, sanitizer common flags, supported OS/architecture lists, and the local interception source files.

## Integration Points

Sanitizer runtimes such as ASan, LSan, and HWASan link `RTInterception` objects to replace or wrap libc/system functions. The tests target the same object libraries to validate platform-specific patching and symbol-resolution behavior.

## Risks

Incorrect architecture or OS lists can omit interception on supported targets. Windows runtime-library settings are deliberate; changing them can multiply unsupported CRT combinations. Header/source lists must stay synchronized with platform files.

## Test/Build Signals

Signals include successful generation of `RTInterception.<arch>` object libraries with RTTI disabled, clean MSVC builds with external-header warnings suppressed, and enabled `InterceptionUnitTests` when test support is configured.
