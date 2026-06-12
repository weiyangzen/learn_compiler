# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PDB/CMakeLists.txt

## Purpose
This CMake file defines the LLDB PDB object-file plugin target. The plugin reads Microsoft Program Database files as debug-info object files.

## Important APIs and Data Structures
The build API is `add_lldb_library(lldbPluginObjectFilePDB PLUGIN ...)`. It compiles `ObjectFilePDB.cpp`, links LLVM `Support`, and links LLDB `lldbCore`, `lldbSymbol`, and `lldbUtility`.

## Control flow
CMake creates a plugin library target during configuration. During build, `ObjectFilePDB.cpp` is compiled and linked into the LLDB plugin set. Runtime entry points are the plugin registration and factory functions implemented in the source file.

## Dependencies
The target's explicit dependencies are small because most PDB parsing types come through LLVM headers/libraries available through the LLDB/LLVM build. The linked LLDB libraries provide module specs, object-file interfaces, symbols, UUIDs, and stream utilities.

## Integration points
The produced plugin target integrates into LLDB's object-file plugin registry under the `pdb` plugin name. It is expected to cooperate with PE/COFF modules that point to PDB debug information.

## Risks
If PDB source expands to use additional LLDB layers, this target may need new link libraries. Build success here only validates the PDB plugin itself; end-to-end PDB debug loading also depends on PE/COFF debug-directory discovery elsewhere.

## Test/Build Signals
Build signals are successful compilation and linkage of `lldbPluginObjectFilePDB`. Runtime signals include recognizing `.pdb` files, returning module specs with Windows triples and PDB UUIDs, and loading PDB files through `ObjectFilePDB::loadPDBFile`.
