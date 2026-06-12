# Research: sources/llvm-project/lldb/source/Plugins/Architecture/Mips/CMakeLists.txt

## Purpose
Defines the build target for LLDB's MIPS architecture plugin.

## Important APIs and Data Structures
Uses `add_lldb_library(lldbPluginArchitectureMips PLUGIN ...)` with `ArchitectureMips.cpp`.

## Control flow
CMake creates the MIPS architecture plugin target when the parent Architecture directory adds this subdirectory.

## Dependencies
Links LLVM `Support` and LLDB libraries `lldbCore`, `lldbTarget`, and `lldbUtility`.

## Integration points
The target supplies the implementation behind `LLDB_PLUGIN_DEFINE(ArchitectureMips)` and `ArchitectureMips::Initialize`.

## Risks
The implementation depends on disassembler and target APIs available through linked LLDB libraries; dependency drift can cause link failures. Removing this source disables MIPS delay-slot breakpoint adjustment.

## Test/Build Signals
Successful build of `lldbPluginArchitectureMips` and runtime availability of the `mips` architecture plugin are the key signals.
