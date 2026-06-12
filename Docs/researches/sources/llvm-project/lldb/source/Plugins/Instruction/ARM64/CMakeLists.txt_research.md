# Research: sources/llvm-project/lldb/source/Plugins/Instruction/ARM64/CMakeLists.txt

## Purpose

This CMake file defines the LLDB ARM64 instruction emulation plugin library. It compiles `EmulateInstructionARM64.cpp` into `lldbPluginInstructionARM64` as an LLDB plugin.

## Important APIs/data structures

- `add_lldb_library(lldbPluginInstructionARM64 PLUGIN ...)` is the central build declaration.
- Source input is `EmulateInstructionARM64.cpp`.
- LLVM link component is `Support`.
- LLDB library dependencies are `lldbCore`, `lldbInterpreter`, `lldbSymbol`, and `lldbPluginProcessUtility`.

## Control flow

CMake evaluates this file when the parent instruction plugin directory adds the ARM64 subdirectory. The file creates one plugin target, attaches its source file, then declares the LLVM and LLDB libraries required to compile and link the target.

## Dependencies

This build file depends on LLDB's `add_lldb_library` CMake function and on the listed LLDB/LLVM component targets existing in the surrounding build. It does not include architecture gating in this file; whether ARM64 should be included is determined by the parent LLDB build configuration and plugin traversal.

## Integration points

The target integrates with LLDB's plugin registration model through the object code in `EmulateInstructionARM64.cpp`. It also integrates with the parent `Instruction/CMakeLists.txt`, which is responsible for adding the `ARM64` subdirectory.

## Risks

Because the target always lists `EmulateInstructionARM64.cpp`, missing or incompatible process-utility register headers will surface as compile failures. If ARM64 emulation starts using additional LLVM MC components, this file would need new `LINK_COMPONENTS`; otherwise link failures may appear only in certain build configurations.

## Test/build signals

The direct build signal is successful creation of `lldbPluginInstructionARM64`. Link failures against LLDB core, interpreter, symbol, or process utility libraries indicate dependency drift. Runtime test signals come from LLDB loading the plugin and resolving the ARM64 emulator factory.
