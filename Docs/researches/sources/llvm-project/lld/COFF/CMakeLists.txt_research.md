# Research: sources/llvm-project/lld/COFF/CMakeLists.txt

## Purpose

This CMake file defines the COFF backend library for LLD. It generates the option parser table and builds `lldCOFF` from COFF-specific source files with the required LLVM components and linker dependencies.

## Important APIs and Data Structures

Important CMake calls are `tablegen(LLVM Options.inc -gen-opt-parser-defs)`, `add_public_tablegen_target(COFFOptionsTableGen)`, and `add_lld_library(lldCOFF ...)`. Source entries include `CallGraphSort.cpp`, `Chunks.cpp`, `COFFLinkerContext.cpp`, `Driver.cpp`, `InputFiles.cpp`, `SymbolTable.cpp`, `Writer.cpp`, and PDB/LTO/ICF support files.

## Control Flow

CMake sets `LLVM_TARGET_DEFINITIONS` to `Options.td`, generates `Options.inc`, defines a public tablegen target, then declares the `lldCOFF` library with source files, LLVM link components, non-LLVM link libraries, and dependencies on option generation and intrinsics.

## Dependencies

The library depends on many LLVM components, including BinaryFormat, DebugInfoCodeView, DebugInfoPDB, LTO, MC, Object, Option, Support, TargetParser, WindowsDriver, plus `lldCommon`, pthread, atomic libraries, `COFFOptionsTableGen`, and `intrinsics_gen`.

## Integration Points

The resulting `lldCOFF` library is consumed by the LLD driver/tools to implement Windows COFF/PE linking. It compiles the context, chunk, and call-graph ordering files researched in this group.

## Risks

Missing a source file can produce link failures or disabled backend features. Missing generated option dependencies can break parallel builds. Link-component drift can fail standalone builds where transitive libraries are not available.

## Test and Build Signals

Signals include successful generation of `Options.inc`, successful build of `lldCOFF`, and passing COFF linker tests that exercise relocation, PDB, LTO, import, and driver-option behavior.
