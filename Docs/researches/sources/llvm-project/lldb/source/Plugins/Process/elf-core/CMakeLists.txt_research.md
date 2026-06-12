# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/CMakeLists.txt

## Purpose
Defines the `lldbPluginProcessElfCore` plugin library build. It lists the ELF core process implementation, thread implementation, architecture-specific register contexts, and register utility code.

## Important APIs and Data Structures
The important build API is `add_lldb_library(... PLUGIN ...)`. Source entries include `ProcessElfCore.cpp`, `ThreadElfCore.cpp`, register contexts for x86, ARM, ARM64, PowerPC, PPC64LE, s390x, RISC-V 32/64, LoongArch64, and `RegisterUtilities.cpp`.

## Control flow
CMake includes this plugin target in LLDB's build graph. The target links LLVM `BinaryFormat` and `Support` components plus LLDB libraries needed for target/process behavior, POSIX dynamic loading, ELF object parsing, and process utility register definitions.

## Dependencies
Direct link dependencies are `lldbCore`, `lldbTarget`, `lldbPluginDynamicLoaderPosixDYLD`, `lldbPluginObjectFileELF`, and `lldbPluginProcessUtility`. LLVM component dependencies are `BinaryFormat` and `Support`.

## Integration points
The target produces the plugin registered by `ProcessElfCore::Initialize`. The source list is the authoritative build integration point for adding or removing architecture-specific core-file register support.

## Risks
If a new architecture context is implemented but omitted here, the code will not be part of the plugin. Conversely, stale entries break the build. The listed `ThreadElfCore.cpp` is outside this work item but is required by the target, so this subset cannot fully explain the plugin alone.

## Test/Build Signals
The main signal is successful configuration and compilation of `lldbPluginProcessElfCore`. Cross-architecture core-file tests verify that every listed register context is actually linked and reachable.
