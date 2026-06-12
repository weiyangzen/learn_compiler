# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/COFF/CMakeLists.txt

## Purpose
This CMake file builds LLDB's Microsoft-style COFF object-file plugin.

## Important APIs/data structures
It defines `lldbPluginObjectFileCOFF` as a plugin library compiling `ObjectFileCOFF.cpp`.

## Control flow
CMake compiles the COFF implementation and links it into LLDB's object-file plugin set.

## Dependencies
The target links LLVM `BinaryFormat`, `Object`, and `Support`, plus LLDB `Core`, `Host`, `Symbol`, and `Target`.

## Integration points
The plugin registers as `COFF` and is used by LLDB's object-file discovery and module-spec APIs for COFF object files.

## Risks
The implementation uses LLVM object parsing heavily; removing the LLVM `Object` dependency would break binary creation and section/symbol iteration. Future debug-info handling may require additional LLDB libraries.

## Test/build signals
Build success produces the COFF object-file plugin. Tests should use `.obj` files for x86, x86_64, ARM, and ARM64 machines.
