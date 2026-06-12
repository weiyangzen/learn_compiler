# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/CMakeLists.txt

## Purpose
This CMake file defines the standalone Scudo compiler-rt component, its compile/link flags, source/header lists, runtime libraries, optional shared build, and tests subdirectory.

## Important APIs/Data Structures
It configures `SCUDO_CFLAGS`, `SCUDO_LINK_FLAGS`, `SCUDO_HEADERS`, `SCUDO_SOURCES`, wrapper source lists, `SCUDO_OBJECT_LIBS`, and `SCUDO_LINK_LIBS`. It calls compiler-rt CMake functions such as `add_compiler_rt_component`, `add_compiler_rt_object_libraries`, and `add_compiler_rt_runtime`.

## Control Flow
The script appends warning/optimization/no-libc++ flags, strips unused `-stdlib`, adds platform-specific flags for Android/Fuchsia/MIPS, configures CRC32 compile flags, optionally includes GWP-ASan and LLVM libc support, builds object libraries for core/C/C++ wrappers, builds static runtimes, optionally builds a shared runtime, and includes tests when enabled.

## Dependencies
It depends on compiler-rt CMake variables and helper macros, supported architecture lists, availability probes for compiler/linker flags, GWP-ASan targets, LLVM libc headers, pthread support, and platform link libraries.

## Integration Points
This is the build integration point for Scudo standalone runtime artifacts `clang_rt.scudo_standalone` and `clang_rt.scudo_standalone_cxx`.

## Risks
Flag interactions are platform-sensitive, especially `-nostdinc++`, unwind library suppression, CRC32 feature flags, and shared-library link hardening. Source/header lists must stay synchronized with actual files.

## Test/Build Signals
Successful CMake configuration and compiler-rt builds signal that Scudo sources, wrappers, optional integrations, and tests are wired correctly for the target platform.
