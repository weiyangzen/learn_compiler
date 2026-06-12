# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Minidump/ObjectFileMinidump.cpp

## Purpose
`ObjectFileMinidump.cpp` implements LLDB plugin registration for the minidump core-save path. It does not read minidump files as `ObjectFile` instances; instead, it exposes `SaveCore` so LLDB can emit minidump files through the object-file plugin mechanism.

## Important APIs and Data Structures
The file defines `LLDB_PLUGIN_DEFINE(ObjectFileMinidump)`, `Initialize`, `Terminate`, stub factory/spec methods returning `nullptr` or empty specs, and `SaveCore`. The local `DumpFailRemoveHolder` RAII helper deletes the partially produced file unless `SetSuccess` is called.

## Control flow
`Initialize` registers the plugin with create, memory-create, module-specification, and save-core callbacks. `CreateInstance`, `CreateMemoryInstance`, and `GetModuleSpecifications` deliberately do no parsing. `SaveCore` asserts validated input, defaults unspecified save style to stack-only, opens the requested output file, creates a `MinidumpFileBuilder`, and calls builder stages in order: reserve header/directories, add system info, module list, misc info, thread list, Linux streams, exceptions, memory list, and dump final file. Any failure logs the failed stage and returns false, leaving the RAII holder to remove the file.

## Dependencies
The implementation depends on `MinidumpFileBuilder`, LLDB plugin manager, module specs, section/process abstractions, LLDB logging, and `llvm::Support::FileSystem` for file creation. It depends on `SaveCoreOptions` for output path and style.

## Integration points
The main integration point is `PluginManager::RegisterPlugin`, which lets LLDB select this plugin for core-file saving. `PluginManager::SaveCore` validates output and process state before this function runs, according to in-code comments.

## Risks
The plugin name and registration callback shape must stay aligned with LLDB's plugin initialization. Because parser functions return null/empty, code expecting minidump object-file reading from this plugin would silently not get it. Failure cleanup depends on `DumpFailRemoveHolder`; future early-success paths must call `SetSuccess` only after the file is complete.

## Test/Build Signals
Build signals are successful linkage with `MinidumpFileBuilder` and plugin manager APIs. Runtime tests should verify save-core dispatch, default style mutation to stack-only, deletion of partial output on injected failures, and successful generation with expected minidump streams.
