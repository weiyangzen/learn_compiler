# Research: sources/llvm-project/lldb/source/Plugins/Instruction/MIPS/CMakeLists.txt

## Purpose

This CMake file defines LLDB's MIPS32 instruction emulator plugin target. It conditionally links the LLVM Mips target component when Mips is part of `LLVM_TARGETS_TO_BUILD`.

## Important APIs/data structures

- `if(Mips IN_LIST LLVM_TARGETS_TO_BUILD)` sets `mips_target` to `Mips`.
- `add_lldb_library(lldbPluginInstructionMIPS PLUGIN ...)` creates the plugin library.
- Source input is `EmulateInstructionMIPS.cpp`.
- LLVM components are `MC`, `Support`, and optionally `${mips_target}`.
- LLDB link libraries are `lldbCore`, `lldbSymbol`, `lldbTarget`, and `lldbPluginProcessUtility`.

## Control flow

CMake first determines whether the LLVM Mips target should be linked. It then declares the plugin target and attaches source, LLVM components, and LLDB library dependencies.

## Dependencies

This build depends on LLVM MC support because the implementation uses LLVM's MC disassembler and instruction metadata. It depends on LLDB core/symbol/target/process utility libraries. Optional linkage to the LLVM Mips target avoids referencing a target component that was not built.

## Integration points

The file connects the MIPS emulator implementation to LLDB's instruction plugin build. The implementation's runtime dependency on LLVM target registration is reflected by the optional `${mips_target}` link component.

## Risks

If `LLVM_TARGETS_TO_BUILD` excludes Mips, the plugin target may still be configured but has no explicit Mips target component link. The implementation includes fallback target initialization only under `__mips__`, so non-MIPS hosts without the LLVM Mips target may be sensitive to configuration choices. Adding new implementation dependencies requires updating this file.

## Test/build signals

Build signals include successful CMake configuration with and without `Mips` in `LLVM_TARGETS_TO_BUILD`, successful linking of `lldbPluginInstructionMIPS`, and runtime ability to construct LLVM MC disassemblers for MIPS triples.
