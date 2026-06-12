# Research: sources/llvm-project/compiler-rt/lib/orc/CMakeLists.txt

## Purpose
This CMake file builds the ORC runtime support library for compiler-rt, selecting platform-specific sources and assembling static runtime archives.

## Important APIs/Data Structures
Important variables include `ORC_COMMON_SOURCES`, `ORC_COMMON_IMPL_HEADERS`, `ORC_CFLAGS`, `ORC_LINK_FLAGS`, `ORC_LINK_LIBS`, `ORC_DEPS`, `ORC_IMPL_HEADERS`, `ORC_SOURCES`, `ORC_ASM_SOURCES`, and `ORC_BUILD_TYPE`. It uses `add_compiler_rt_component`, `add_compiler_rt_object_libraries`, and `add_compiler_rt_runtime`.

## Control Flow
The file defines common sources/headers, adds compiler-rt and LLVM include paths, creates the `orc` component, configures C++ header dependencies, then branches by platform. Apple builds Mach-O platform sources and assembly. Windows builds COFF sources and adjusts MSVC runtime/exceptions flags. Other platforms build ELF-nix sources and TLS/reentry assembly. For each supported, targetable architecture it builds `RTOrc` objects and an `orc_rt` runtime archive. Tests are always added through `add_subdirectory(tests)`.

## Dependencies
Dependencies include compiler-rt common/C++ flags, unwinder and C++ link libraries, LLVM include directories, optional libc++ headers, and platform assembly/source files.

## Integration Points
This is the build entry for ORC runtime components used by JIT-linked or instrumented binaries requiring ORC runtime support.

## Risks
Platform branching and architecture gating are central. Missing assembly for an architecture or incorrect include paths can break runtime builds. MSVC-specific exception disabling changes compile behavior for the Windows path.

## Test/Build Signals
Successful `orc_rt` runtime generation for each `ORC_SUPPORTED_ARCH` and successful traversal into `lib/orc/tests` are the primary signals.
