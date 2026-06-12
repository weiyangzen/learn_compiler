# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/NativePDB/CMakeLists.txt

## Purpose
This CMake file defines the LLDB NativePDB symbol-file plugin library. The plugin uses LLVM's native PDB readers and LLDB Clang type-system support to provide debug information for PDB files without DIA.

## Important APIs/data structures
The target is `lldbPluginSymbolFileNativePDB`. It compiles register mapping, compile-unit indexing, DWARF-location conversion, Clang AST building, FPO translation, PDB indexing, UID encoding, utility helpers, `SymbolFileNativePDB.cpp`, and `UdtRecordCompleter.cpp`.

It links LLVM components `DebugInfoCodeView`, `DebugInfoPDB`, `Support`, and `TargetParser`; LLDB libraries `lldbCore`, `lldbSymbol`, `lldbUtility`, `lldbPluginTypeSystemClang`, and `lldbPluginObjectFilePDB`; and Clang libraries `clangAST` and `clangLex`.

## Control flow
At configure time, LLDB's CMake macros create the plugin target and dependency graph. At build time, the listed source files compile into one plugin library.

## Dependencies
The dependency list reflects the plugin's major subsystems: CodeView/PDB parsing, address and symbol support, Clang AST creation, and PDB object-file access.

## Integration points
The target integrates with LLDB's plugin build and registration mechanisms. It must include both symbol-file and object-file PDB support because the symbol plugin consumes PDB file streams exposed by the object-file layer.

## Risks
NativePDB spans LLVM CodeView/PDB, LLDB symbol model, and Clang AST APIs. Adding features commonly requires updating both source lists and link dependencies. Missing `clangAST`/`clangLex` or `lldbPluginTypeSystemClang` would break AST-builder functionality.

## Test/build signals
Build signals include successful compilation and linking of `lldbPluginSymbolFileNativePDB`. Runtime signals include loading PDB-backed targets, resolving symbols/compile units/types, and constructing Clang types from PDB records.
