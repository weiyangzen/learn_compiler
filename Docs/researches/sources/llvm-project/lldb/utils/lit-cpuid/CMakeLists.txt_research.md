# Research: sources/llvm-project/lldb/utils/lit-cpuid/CMakeLists.txt

## Purpose
Builds the lit-cpuid helper executable when LLDB is targeting x86-family architectures.

## Important APIs/Data Structures
LLVM_TARGETS_TO_BUILD, CMAKE_SYSTEM_PROCESSOR, add_lldb_tool, LINK_COMPONENTS Support, target_link_libraries PRIVATE LLVMTestingSupport.

## Control Flow
CMake checks whether X86 is among LLVM targets or the host processor matches i[3-6]86/x86/amd64, then builds lit-cpuid.cpp as an LLDB tool linked with Support and LLVMTestingSupport.

## Dependencies
Depends on LLDB tool CMake helpers and LLVM Support/TestingSupport.

## Integration Points
Provides a lit helper for feature checks in LLDB tests on x86-capable builds.

## Risks
Architecture detection is conditional and regex-based; non-x86 builds will not produce this tool even if cross-testing needs it.

## Test/Build Signals
Configuration/build signal is whether the lit-cpuid tool target is created and linked.
