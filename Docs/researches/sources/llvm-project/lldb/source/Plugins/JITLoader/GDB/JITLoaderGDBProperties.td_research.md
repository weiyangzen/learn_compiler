# Research: sources/llvm-project/lldb/source/Plugins/JITLoader/GDB/JITLoaderGDBProperties.td

## Purpose
This TableGen file defines the user-facing property schema for LLDB's GDB JIT loader plugin. It declares the `plugin.jit-loader.gdb.enable` setting and its default behavior.

## Important APIs and Data Structures
The file includes `PropertiesBase.td` and defines a property under `Definition = "jitloadergdb", Path = "plugin.jit-loader.gdb"`. The `Enable` property is an enum, global, defaults to `eEnableJITLoaderGDBDefault`, uses `OptionEnumValues(g_enable_jit_loader_gdb_enumerators)`, and has a descriptive help string.

## Control flow
TableGen consumes this schema to generate property definition, enum, and JSON files. The C++ plugin includes the generated `.inc` files and maps property access to the local `EnableJITLoaderGDB` enum.

## Dependencies
The schema depends on enum values declared in `JITLoaderGDB.cpp` via `g_enable_jit_loader_gdb_enumerators`. It also depends on LLDB's TableGen property infrastructure.

## Integration points
The generated setting is registered during `JITLoaderGDB::DebuggerInitialize`. `CreateInstance` reads the property to decide whether the plugin should be created for a process.

## Risks
The enum names in the TableGen default and C++ enumerator array must remain synchronized. The description states the platform-specific default policy, so any policy change in C++ must be reflected here to avoid misleading users.

## Test/Build Signals
Build signals include successful generation of property `.inc` and JSON files. Tests should verify the setting exists, accepts default/on/off values, and changes plugin instantiation behavior.
