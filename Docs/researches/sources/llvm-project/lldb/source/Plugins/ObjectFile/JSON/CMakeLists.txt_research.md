# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/JSON/CMakeLists.txt

## Purpose

`CMakeLists.txt` declares the LLDB JSON object-file plugin library. It tells the LLDB build system to compile `ObjectFileJSON.cpp` as a plugin and links it against the LLVM and LLDB components needed for JSON parsing, target triple handling, modules, symbols, and utility services.

## Important APIs and Data Structures

- `add_lldb_library(lldbPluginObjectFileJSON PLUGIN ...)` creates the plugin target.
- Source list: `ObjectFileJSON.cpp`.
- `LINK_COMPONENTS` lists LLVM `Support` and `TargetParser`.
- `LINK_LIBS` lists `lldbCore`, `lldbHost`, `lldbSymbol`, and `lldbUtility`.

## Control flow

During CMake configuration, this file contributes the `lldbPluginObjectFileJSON` target to the LLDB build graph. The `PLUGIN` marker makes it part of LLDB's plugin build machinery. Build generation then compiles `ObjectFileJSON.cpp` and links it with the declared LLVM components and LLDB libraries.

## Dependencies

The file depends on LLDB's CMake helper `add_lldb_library` being available from the enclosing build. The target depends on LLVM Support for JSON and utility code, LLVM TargetParser for architecture triples, and LLDB core/host/symbol/utility libraries used by the plugin implementation.

## Integration points

This target integrates the JSON object-file reader into the LLDB plugin set. Its resulting library provides the `ObjectFileJSON` plugin registration code compiled from `ObjectFileJSON.cpp`, allowing LLDB plugin initialization to discover and register the JSON reader.

## Risks

Missing `Support` would break JSON and logging support, missing `TargetParser` could break triple handling, and missing LLDB libraries would surface as unresolved symbols for modules, files, sections, symbols, or data extractors. Adding sources or dependencies to `ObjectFileJSON.cpp` requires keeping this target's link declarations in sync.

## Test/Build Signals

The primary build signal is successful generation and linking of `lldbPluginObjectFileJSON`. Runtime/test signals include LLDB startup registering the JSON object-file plugin and JSON object-file tests loading without unresolved plugin symbols.
