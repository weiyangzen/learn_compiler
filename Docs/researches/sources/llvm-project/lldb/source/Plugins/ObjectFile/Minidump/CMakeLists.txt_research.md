# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Minidump/CMakeLists.txt

## Purpose
This CMake file defines the LLDB Minidump object-file plugin target. The plugin is architecturally an object-file plugin only so LLDB can route `SaveCore` to minidump writing; the runtime parser side is intentionally minimal in the listed source.

## Important APIs and Data Structures
The key build API is `add_lldb_library(lldbPluginObjectFileMinidump PLUGIN ...)`. The target compiles `ObjectFileMinidump.cpp` and `MinidumpFileBuilder.cpp`. It declares LLVM `Support` as a linked component and links LLDB libraries needed for file handling, object/plugin registration, symbol/core-save interfaces, process state, utility types, and process-minidump register utilities.

## Control flow
At configure time, CMake creates a plugin library target. At build time, both source files are compiled into that plugin and linked with `lldbCore`, `lldbHost`, `lldbSymbol`, `lldbTarget`, `lldbUtility`, and `lldbPluginProcessUtility`. Runtime control flow then starts from plugin registration in `ObjectFileMinidump.cpp` and minidump emission in `MinidumpFileBuilder.cpp`.

## Dependencies
The target depends on LLVM Support plus LLDB's core, host, symbol, target, and utility layers. The explicit `lldbPluginProcessUtility` dependency is important because the builder uses minidump register-context structures from process utility code.

## Integration points
This build file is integrated into LLDB's plugin build graph as a `PLUGIN` target. The output target name is the name LLDB's generated plugin initialization infrastructure expects when enabling object-file plugins.

## Risks
Removing `lldbPluginProcessUtility` would break architecture-specific minidump register-context use. Adding parser code without adjusting link libraries could create missing symbols. Because this plugin does not implement real `ObjectFile` creation, build success alone does not imply minidump reading support.

## Test/Build Signals
Primary signals are successful CMake generation, compilation of both source files, and linking of `lldbPluginObjectFileMinidump`. Runtime signals should come from `process save-core --style` paths that select minidump output and validate that the generated file contains header, directory, system, module, thread, exception, and memory streams.
