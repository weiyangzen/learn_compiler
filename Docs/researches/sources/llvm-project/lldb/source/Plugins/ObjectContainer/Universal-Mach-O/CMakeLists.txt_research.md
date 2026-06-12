# Research: sources/llvm-project/lldb/source/Plugins/ObjectContainer/Universal-Mach-O/CMakeLists.txt

## Purpose
This CMake file builds LLDB's universal Mach-O object-container plugin for fat binaries.

## Important APIs/data structures
It defines `lldbPluginObjectContainerMachOArchive` as a plugin library compiling `ObjectContainerUniversalMachO.cpp`.

## Control flow
CMake compiles the implementation and links it with LLDB libraries for plugin registration, host/file access, object-file dispatch, target architecture selection, and utility support.

## Dependencies
The target links `lldbCore`, `lldbHost`, `lldbSymbol`, `lldbTarget`, and `lldbUtility`.

## Integration points
The target produces the plugin registered as `mach-o`, which is used to select architecture slices from universal Mach-O files.

## Risks
Missing target support would affect default architecture selection. The plugin name and target name differ (`mach-o` vs `MachOArchive`), so generated registration must remain consistent.

## Test/build signals
Build success produces the universal Mach-O container plugin. Tests should open fat Mach-O files containing multiple 32-bit and 64-bit slices.
