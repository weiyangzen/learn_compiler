# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/PDB/CMakeLists.txt

## Purpose

This CMake file defines the LLDB `lldbPluginSymbolFilePDB` plugin target and generated property artifacts for the PDB symbol-file plugin. It wires the PDB AST parser, PDB location converter, and `SymbolFilePDB.cpp` into the LLDB build.

## Important APIs/data structures

- `lldb_tablegen` generates `SymbolFilePDBProperties.inc`, `SymbolFilePDBPropertiesEnum.inc`, and `SymbolFilePDBProperties.json` from `SymbolFilePDBProperties.td`.
- `add_lldb_library(lldbPluginSymbolFilePDB PLUGIN ...)` declares the plugin library and source files.
- `LINK_COMPONENTS` adds LLVM `DebugInfoPDB` and `Support`.
- `LINK_LIBS` adds LLDB core/symbol/utility libraries, the native PDB plugin, and the Clang type-system plugin.
- `CLANG_LIBS` adds `clangAST` and `clangLex`.
- `add_dependencies` ensures property TableGen targets are built before the plugin.

## Control flow

CMake first declares three generated property outputs. It then creates the plugin library from `PDBASTParser.cpp`, `PDBLocationToDWARFExpression.cpp`, and `SymbolFilePDB.cpp`, linking against LLVM, LLDB, native PDB, and Clang libraries. Finally, explicit dependencies are added for two generated property headers used by the plugin code.

## Dependencies

- Local source files: `PDBASTParser.cpp`, `PDBLocationToDWARFExpression.cpp`, and `SymbolFilePDB.cpp`.
- TableGen input: `SymbolFilePDBProperties.td`.
- LLVM components: `DebugInfoPDB`, `Support`.
- LLDB libraries: `lldbCore`, `lldbPluginSymbolFileNativePDB`, `lldbSymbol`, `lldbUtility`, `lldbPluginTypeSystemClang`.
- Clang libraries: `clangAST`, `clangLex`.

## Integration points

- The plugin links against `lldbPluginSymbolFileNativePDB`, so the DIA-style PDB plugin can share native PDB helper code where needed.
- Generated property files integrate with LLDB plugin configuration and settings.
- The target is marked `PLUGIN`, making it part of LLDB's plugin loading/registration model.

## Risks

- Source or dependency changes in PDB/native PDB code require this list to stay synchronized.
- The JSON TableGen output has no explicit dependency in `add_dependencies`, which may be intentional if not consumed during this target build but is worth checking if build ordering changes.
- Tight linking to both DIA-style and native PDB code can produce dependency cycles if native helpers start depending back on this plugin.

## Test/build signals

- Primary signal is a successful CMake/Ninja build of `lldbPluginSymbolFilePDB`.
- Generated property headers should exist before compiling files that include them.
- Link failures here usually indicate missing LLVM DebugInfoPDB, Clang AST/Lex, native PDB plugin, or LLDB type-system dependencies.
