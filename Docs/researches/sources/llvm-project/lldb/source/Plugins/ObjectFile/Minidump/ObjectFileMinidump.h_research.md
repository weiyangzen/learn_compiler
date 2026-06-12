# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Minidump/ObjectFileMinidump.h

## Purpose
This header declares the minidump object-file plugin shim used for core-file saving. The comments make the architectural intent explicit: minidumps are core files, not LLDB `ObjectFile` objects here, but core-file emission currently routes through object-file plugins.

## Important APIs and Data Structures
`ObjectFileMinidump` derives from `lldb_private::PluginInterface`, not `ObjectFile`. It declares plugin lifecycle methods, plugin name and description, object-file creation callbacks, module-specification discovery, and `SaveCore`. The constructor is private because this class is not meant to be instantiated for normal object parsing.

## Control flow
The header-defined contract allows LLDB plugin registration to expose save-core behavior while returning no object-file instances. Runtime control enters via `SaveCore` after `PluginManager` selects the plugin for minidump output.

## Dependencies
The header includes LLDB `ObjectFile`, `SaveCoreOptions`, and `ArchSpec` declarations. It uses LLDB smart pointer aliases and data extractor/file spec types in callback signatures.

## Integration points
The callback signatures match object-file plugin registration: file-backed creation, memory-backed creation, module specification scanning, and core saving. This keeps minidump saving integrated with existing LLDB commands without introducing a separate core-writer plugin type.

## Risks
The inheritance from `PluginInterface` instead of `ObjectFile` is intentional but unusual for an object-file plugin; maintainers may incorrectly add instance behavior. If LLDB later moves core saving to another plugin family, this header should migrate with it as the comments state.

## Test/Build Signals
Compile-time signals include matching callback signatures expected by `PluginManager::RegisterPlugin`. Behavioral signals are that minidump save-core works while normal object-file probing returns no minidump object reader.
