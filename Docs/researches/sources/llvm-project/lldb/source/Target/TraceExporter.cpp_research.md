# Research: sources/llvm-project/lldb/source/Target/TraceExporter.cpp

## Purpose
`TraceExporter.cpp` implements plugin lookup for trace exporters. It provides the common factory entry point used to create an exporter by plugin name.

## Important APIs and data structures
- `TraceExporter::FindPlugin()` returns `Expected<TraceExporterUP>`.
- `PluginManager::GetTraceExporterCreateCallback()` supplies registered exporter factories.
- `createInvalidPlugInError()` creates an `std::errc::invalid_argument` error when no exporter matches.

## Control flow
`FindPlugin()` asks the plugin manager for a create callback by name. If present, it invokes the callback and returns the resulting unique pointer. Otherwise, it returns a formatted invalid-plugin error.

## Dependencies
The file depends on `TraceExporter.h`, `PluginManager`, LLVM `Expected`, `Error`, and string error utilities.

## Integration points
Trace export commands or APIs call `TraceExporter::FindPlugin()` before invoking exporter-specific serialization. Exporter plugins register their callbacks with `PluginManager`.

## Risks
The error message spells "exporter" as "expoter", which is source-visible in user-facing diagnostics. This file only performs lookup; it does not validate exporter capability, trace compatibility, or output format support.

## Test/build signals
Tests should cover successful plugin lookup, unknown exporter names, and diagnostic text. Build coverage is minimal and requires Core plugin-manager and Target trace-exporter headers.
