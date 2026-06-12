# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/CMakeLists.txt

## Purpose
Builds the main LLDB DWARF symbol-file plugin and generates its TableGen-backed settings artifacts.

## Important APIs/data structures
The file runs `lldb_tablegen` for `SymbolFileDWARFProperties.inc`, `SymbolFileDWARFPropertiesEnum.inc`, and `SymbolFileDWARFProperties.json`. It defines `lldbPluginSymbolFileDWARF` from a large set of DWARF source files, including this work item's `AppleDWARFIndex.cpp`, `DIERef.cpp`, and `DWARFASTParser.cpp`.

## Control flow
CMake first configures property-generation targets, then builds the DWARF plugin target, links required LLVM/LLDB/Clang libraries, and adds dependencies from the plugin to the generated property headers.

## Dependencies
The target links LLVM `DebugInfoDWARF` and `Support`; LLDB core, expression, host, interpreter, symbol, target, utility, value-object, Objective-C/C++ language, Clang expression parser, and Clang type-system plugins; and Clang `clangAST` and `clangBasic`.

## Integration points
This is the build entry point for LLDB's DWARF symbol-file implementation. It includes index implementations, DIE abstractions, parsers, units, debug maps, DWO, wasm, and Clang AST parsing support.

## Risks
The dependency surface is broad and includes language/type-system plugins, so build ordering and plugin dependency policy matter. New DWARF source files or generated property dependencies must be added here or they will not build into the plugin.

## Test/build signals
Successful TableGen outputs and successful build of `lldbPluginSymbolFileDWARF` are the primary signals. Link errors usually identify missing LLDB, LLVM, or Clang dependencies. Runtime smoke tests should verify DWARF plugin registration and settings availability.
