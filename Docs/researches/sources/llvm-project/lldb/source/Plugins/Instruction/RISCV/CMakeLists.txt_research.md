# Research: sources/llvm-project/lldb/source/Plugins/Instruction/RISCV/CMakeLists.txt

## Purpose
This CMake file defines the LLDB RISC-V instruction-emulation plugin target.

## Important APIs/data structures
It calls `add_lldb_library(lldbPluginInstructionRISCV PLUGIN ...)` and builds `EmulateInstructionRISCV.cpp`. It links LLVM `Support` and LLDB `lldbCore`, `lldbInterpreter`, `lldbSymbol`, and `lldbPluginProcessUtility`.

## Control flow
When included by the parent CMake hierarchy, this file creates the RISC-V plugin library target. The generated build compiles the emulator and links it with LLDB's core instruction-emulation and register utility dependencies.

## Dependencies
The dependencies match the implementation's use of LLDB core emulation, symbol/unwind types, interpreter option values, and process-utility register metadata.

## Integration points
The target participates in LLDB's plugin system through the `PLUGIN` target kind and the `LLDB_PLUGIN_DEFINE_ADV` macro in the implementation.

## Risks
Future expansion of the emulator, especially expression or target APIs, may require adding link dependencies here. Missing dependencies show up as link errors in plugin builds.

## Test/build signals
The primary build signal is successful creation and linking of `lldbPluginInstructionRISCV`. Runtime signals include plugin registration and discovery for RISC-V triples.
