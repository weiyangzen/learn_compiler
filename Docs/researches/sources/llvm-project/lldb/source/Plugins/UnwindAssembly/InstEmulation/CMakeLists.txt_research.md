# Research: sources/llvm-project/lldb/source/Plugins/UnwindAssembly/InstEmulation/CMakeLists.txt

## Purpose
This file builds the instruction-emulation unwind assembly plugin. The plugin derives unwind plans by driving architecture-specific `EmulateInstruction` implementations.

## Important APIs and Data Structures
The CMake target is `lldbPluginUnwindAssemblyInstEmulation`, declared with `add_lldb_library(... PLUGIN ...)`. Its only source is `UnwindAssemblyInstEmulation.cpp`.

## Control flow
CMake creates a plugin library target and links it against LLDB core libraries. The runtime control flow lives in `UnwindAssemblyInstEmulation.cpp`, whose registration is compiled into this target.

## Dependencies
The target links `lldbCore`, `lldbSymbol`, and `lldbTarget`. Those libraries provide address ranges, disassembly/instruction emulation dependencies through target facilities, and `UnwindPlan`.

## Integration points
The target integrates with the parent `UnwindAssembly` plugin directory and LLDB's plugin manager. It contributes a plugin named `inst-emulation`.

## Risks
Missing `lldbTarget` or `lldbSymbol` linkage would break unresolved references for instruction emulation or unwind-plan APIs. Adding new source files requires updating this target.

## Test/Build Signals
Successful build of `lldbPluginUnwindAssemblyInstEmulation` is the direct build signal. Runtime tests should exercise plugin discovery and generation of non-call-site unwind plans for architectures with a suitable instruction emulator.
