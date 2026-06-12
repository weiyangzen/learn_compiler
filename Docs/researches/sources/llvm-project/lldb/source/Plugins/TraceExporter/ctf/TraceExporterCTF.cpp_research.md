# Research: sources/llvm-project/lldb/source/Plugins/TraceExporter/ctf/TraceExporterCTF.cpp

## Purpose
This file implements plugin registration for the Chrome Trace Format trace exporter.

## Important APIs/data structures
Important functions are `GetThreadTraceExportCommand`, `TraceExporterCTF::Initialize`, `Terminate`, and `CreateInstance`. The `LLDB_PLUGIN_DEFINE(TraceExporterCTF)` macro defines plugin metadata hooks.

## Control flow
Initialization registers the `ctf` trace exporter with `PluginManager`, providing a plugin description, factory, and thread trace export command factory. Termination unregisters the factory. `CreateInstance` returns a new `TraceExporterCTF`.

## Dependencies
The file depends on `TraceExporterCTF.h`, `CommandObjectThreadTraceExportCTF.h`, LLDB `PluginManager`, and C++ memory utilities.

## Integration points
This is the plugin boundary that makes `thread trace export ctf` available in LLDB and allows generic trace exporter creation by plugin name.

## Risks
Registration and unregistration must use the same factory function. The exporter itself has little behavior beyond command registration, so most user-visible failures happen in the command or HTR layers.

## Test/build signals
Build tests should link the plugin and command object. Runtime tests should verify plugin initialization registers the `ctf` exporter and that termination removes it cleanly.
