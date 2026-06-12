# Research: sources/llvm-project/lldb/source/Plugins/ObjectContainer/Mach-O-Fileset/CMakeLists.txt

## Purpose
This CMake file builds the Mach-O fileset object-container plugin.

## Important APIs/data structures
It defines `lldbPluginObjectContainerMachOFileset` as a plugin library compiling `ObjectContainerMachOFileset.cpp`.

## Control flow
CMake compiles the source and links it with LLDB libraries required for module specs, file/memory object-file discovery, target/process support, and utility data buffers.

## Dependencies
The target links `lldbCore`, `lldbHost`, `lldbSymbol`, `lldbTarget`, and `lldbUtility`.

## Integration points
The built plugin registers `mach-o-fileset`, including both file-backed and memory-backed container creation paths.

## Risks
If `lldbTarget` or `lldbUtility` is omitted, memory-backed fileset parsing and writable data-buffer handling may fail at link time.

## Test/build signals
Build success produces the plugin. Functional tests should cover kernel-cache or dyld-style Mach-O filesets, module-spec enumeration, and memory-loaded fileset creation.
