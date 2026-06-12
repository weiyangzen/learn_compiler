# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/CMakeLists.txt

## Purpose
Defines the parent CMake aggregation point for LLDB SymbolFile plugins.

## Important APIs/data structures
The file sets directory properties `LLDB_PLUGIN_KIND`, `LLDB_ACCEPTABLE_PLUGIN_DEPENDENCIES`, and `LLDB_TOLERATED_PLUGIN_DEPENDENCIES`, then adds subdirectories for individual symbol-file plugins: `Breakpad`, `CTF`, `DWARF`, `JSON`, `NativePDB`, `PDB`, and `Symtab`.

## Control flow
CMake visits this directory, assigns plugin metadata to child targets, and descends into each plugin subdirectory. Child CMake files then define concrete plugin libraries.

## Dependencies
The directory-level dependency policy says SymbolFile plugins may accept `ObjectFile` dependencies and tolerate `Language` and `TypeSystem` dependencies, with a note that `TypeSystem` participates in a dependency loop with `SymbolFile`.

## Integration points
This file is the build-system integration point that enrolls all symbol-file plugins in LLDB's build. The properties influence plugin dependency validation for every child target.

## Risks
Adding a new SymbolFile plugin requires adding its subdirectory here. Incorrect directory properties can reject valid plugin dependencies or hide unintended dependency loops.

## Test/build signals
Configuration should show all listed plugin subdirectories included. Build failures in children can indicate missing subdirectory entries, invalid dependency declarations, or plugin-kind policy violations.
