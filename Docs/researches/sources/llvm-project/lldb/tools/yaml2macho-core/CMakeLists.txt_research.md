# Research: sources/llvm-project/lldb/tools/yaml2macho-core/CMakeLists.txt

## Purpose
Defines the build target for `yaml2macho-core`, the LLDB utility that converts a YAML core description into a Mach-O core file.

## Important APIs/data structures
Uses the `add_lldb_tool` CMake helper with source files `CoreSpec.cpp`, `LCNoteWriter.cpp`, `MemoryWriter.cpp`, `ThreadWriter.cpp`, `Utility.cpp`, and `yaml2macho.cpp`. It specifies LLVM `Support` as a link component and LLDB utility/system libraries as link libraries.

## Control flow
CMake registers a single executable target and passes the listed implementation files into the normal LLDB tool build machinery. No conditional source selection is present in this file.

## Dependencies
Depends on LLDB's CMake helper macros, LLVM Support, `lldbUtility`, and `${LLDB_SYSTEM_LIBS}`. The implementation files pull in Mach-O binary format support and LLDB UUID utilities.

## Integration points
Integrates the YAML-to-Mach-O core generator into the LLDB tools build, making it available to tests and developer workflows that need synthetic Mach-O core files.

## Risks
Missing any listed source file or library dependency will break target generation or linking. Because the tool is platform-format-specific, build environments without the expected LLVM Mach-O support would expose configuration issues.

## Test/build signals
The build signal is successful creation of the `yaml2macho-core` tool. Link failures point to missing `Support`, `lldbUtility`, or system library dependencies.
