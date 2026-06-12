# Research: sources/llvm-project/lldb/source/Plugins/UnwindAssembly/x86/CMakeLists.txt

## Purpose
This file builds the x86 unwind assembly plugin. It compiles the plugin wrapper and x86 instruction inspection engine into an LLDB plugin library.

## Important APIs and Data Structures
The build target is `lldbPluginUnwindAssemblyX86`, created by `add_lldb_library(... PLUGIN ...)`. Sources are `UnwindAssembly-x86.cpp` and `x86AssemblyInspectionEngine.cpp`.

## Control flow
CMake defines the plugin library and links LLVM disassembly components plus LLDB libraries. Runtime behavior is provided by the compiled C++ sources.

## Dependencies
The target links LLVM `Support`, `MC`, and `MCDisassembler`, and LLDB `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbUtility`. These dependencies are needed for address handling, unwind plans, register contexts, and LLVM disassembly.

## Integration points
The target integrates with the parent `UnwindAssembly` plugin directory and registers a plugin named `x86`. It provides x86 and x86_64 assembly inspection for LLDB unwinding.

## Risks
The plugin depends on LLVM disassembler support being available. Removing `MCDisassembler` or `lldbUtility` linkage would likely break the engine build or runtime disassembly.

## Test/Build Signals
The primary build signal is successful construction of `lldbPluginUnwindAssemblyX86`. Runtime signals include plugin registration and correct non-call-site, call-site augmentation, fast unwind, and first-non-prologue behavior for i386 and x86_64 functions.
