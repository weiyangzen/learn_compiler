# Research: sources/llvm-project/bolt/CMakeLists.txt

## Purpose
This is the top-level CMake entry point for LLVM BOLT. It supports both in-tree LLVM builds and standalone BOLT builds, selects supported targets, configures optional runtime libraries, controls BOLT tests/docs/tools, and generates configured headers for runtime library paths and target enumeration.

## Important APIs/Data Structures
Important CMake variables include `BOLT_SOURCE_DIR`, `BOLT_BINARY_DIR`, `BOLT_BUILT_STANDALONE`, `BOLT_TARGETS_TO_BUILD`, `BOLT_ENABLE_RUNTIME`, `BOLT_INCLUDE_TESTS`, `BOLT_BUILD_TOOLS`, `BOLT_CLANG_EXE`, and `BOLT_LLD_EXE`. The file imports LLVM CMake helpers such as `AddLLVM`, `TableGen`, and local `AddBOLT`. It also defines runtime library path variables like `LIBBOLT_RT_INSTR` and `LIBBOLT_RT_HUGIFY`.

## Control Flow
CMake first establishes project mode and common modules. In standalone mode it finds LLVM, imports LLVM definitions and include/library directories, and sets output directories. It then computes the default BOLT target list as the intersection of BOLT-supported targets (`AArch64`, `X86`, `RISCV`) and `LLVM_TARGETS_TO_BUILD`, validates any user override, and emits status messages per target.

Runtime support defaults on for native Linux/Darwin x86_64, AArch64/arm64, or riscv64 builds. If enabled, it warns when `/proc/self/map_files` cannot be read, then creates an `ExternalProject_Add(bolt_rt)` runtime build. Test inclusion is conditional on `LLVM_INCLUDE_TESTS` plus clang and lld availability. Finally, it includes `AddBOLT`, creates the `bolt` metatarget, adds `lib` and `tools`, optionally adds tests/docs, and configures generated include files.

## Dependencies
The build depends on LLVM CMake infrastructure, LLVM target configuration, GNU install directories, optional `ExternalProject`, and optionally clang/lld for tests. Runtime building depends on the host processor/OS, selected compilers, `CMAKE_MAKE_PROGRAM`, LLVM library directory, and optional sysroot propagation.

## Integration Points
This file is the integration boundary between BOLT and the larger LLVM monorepo. It contributes install targets through `add_llvm_install_targets`, routes BOLT tool definitions through `AddBOLT.cmake`, wires generated headers into `${CMAKE_CURRENT_BINARY_DIR}/include`, and delegates implementation to `bolt/lib`, `bolt/tools`, `bolt/test`, `bolt/unittests`, and `bolt/docs`.

## Risks
Target selection is strict: enabling BOLT with an empty target list or targets not present in `LLVM_TARGETS_TO_BUILD` is fatal. Runtime support uses an external nested CMake build, so toolchain variables and sysroot propagation must stay aligned with the parent build. Test availability depends on clang and lld configuration, so a build can succeed while BOLT tests are silently disabled with only a warning.

## Test/Build Signals
Useful configure signals are `Targeting <target> in llvm-bolt`, `Building BOLT runtime libraries for <processor>`, and warnings about unavailable tests or `/proc/self/map_files`. Build targets include `bolt`, `install-bolt`, optional `bolt_rt`/`install-bolt_rt`, BOLT tools, unit tests, lit tests, and docs depending on options.
