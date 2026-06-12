# Research: sources/llvm-project/lldb/source/Plugins/Instruction/MIPS64/CMakeLists.txt

## Purpose

This CMake file defines LLDB's MIPS64 instruction emulator plugin target. It mirrors the MIPS32 plugin build shape while compiling `EmulateInstructionMIPS64.cpp` into a separate `lldbPluginInstructionMIPS64` plugin.

## Important APIs/data structures

- `if(Mips IN_LIST LLVM_TARGETS_TO_BUILD)` optionally sets `mips_target` to `Mips`.
- `add_lldb_library(lldbPluginInstructionMIPS64 PLUGIN ...)` creates the plugin target.
- Source input is `EmulateInstructionMIPS64.cpp`.
- LLVM components are `MC`, `Support`, and optionally `${mips_target}`.
- LLDB link libraries are `lldbCore`, `lldbHost`, `lldbInterpreter`, `lldbSymbol`, and `lldbPluginProcessUtility`.

## Control flow

CMake checks whether the LLVM Mips target is part of the configured target list, then declares the MIPS64 plugin library with its source and dependencies. This file does not inspect source availability beyond naming the implementation file.

## Dependencies

The file depends on LLDB's CMake helper infrastructure, LLVM MC/Support, optional LLVM Mips target support, and the listed LLDB libraries. Compared with the MIPS32 target, it also links `lldbHost` and `lldbInterpreter` and does not link `lldbTarget`.

## Integration points

The parent instruction plugin directory adds this subdirectory. The produced library is the build artifact that should contain the MIPS64 emulator's plugin registration and runtime behavior.

## Risks

Only the CMake file is in this work item; the referenced `EmulateInstructionMIPS64.cpp` is outside the listed scope. Any source-level dependency drift must be inferred from link failures. As with the MIPS32 build, excluding the LLVM Mips target can affect whether MC target lookup succeeds at runtime.

## Test/build signals

Configuration should succeed with valid LLDB and LLVM targets. The direct build signal is successful linking of `lldbPluginInstructionMIPS64`. Runtime signals would include plugin registration and emulator creation for MIPS64 triples, but those behaviors live in the implementation file outside this research scope.
