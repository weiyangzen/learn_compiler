# Research: sources/llvm-project/lldb/source/Plugins/Disassembler/LLVMC/CMakeLists.txt

## Purpose
Defines the build target for LLDB's LLVM MC-backed disassembler plugin.

## Important APIs and Data Structures
Uses `add_lldb_library(lldbPluginDisassemblerLLVMC PLUGIN ...)` with `DisassemblerLLVMC.cpp`.

## Control flow
CMake creates a plugin library that links all configured LLVM targets and MC disassembler components. The parent Disassembler CMake file includes this directory.

## Dependencies
Links `${LLVM_TARGETS_TO_BUILD}`, LLVM `MC`, `MCDisassembler`, `RuntimeDyld`, `Support`, and `TargetParser`, plus LLDB libraries `lldbCore`, `lldbSymbol`, and `lldbTarget`.

## Integration points
The target supplies `LLDB_PLUGIN_DEFINE(DisassemblerLLVMC)` and the `llvm-mc` disassembler plugin registered by `DisassemblerLLVMC::Initialize`.

## Risks
The plugin requires LLVM target backends; limiting `${LLVM_TARGETS_TO_BUILD}` limits disassembly coverage. Missing MC or target-parser dependencies would break target lookup, instruction decoding, or feature parsing.

## Test/Build Signals
Successful build of `lldbPluginDisassemblerLLVMC` is the primary signal. Runtime signals include `Disassembler::FindPlugin` returning `llvm-mc` for supported architectures and successful instruction decoding.
