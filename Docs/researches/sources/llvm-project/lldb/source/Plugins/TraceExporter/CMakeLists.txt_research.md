# Research: sources/llvm-project/lldb/source/Plugins/TraceExporter/CMakeLists.txt

## Purpose
This CMake file establishes the `TraceExporter` plugin kind for the directory and adds the common and CTF trace exporter subdirectories.

## Important APIs/data structures
The relevant CMake commands are `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND TraceExporter)`, `add_subdirectory(common)`, and `add_subdirectory(ctf)`.

## Control flow
During configuration, the directory property marks child plugin libraries as trace exporters, then CMake descends into the shared HTR support and CTF exporter builds.

## Dependencies
It depends on LLDB's CMake plugin infrastructure and the presence of `common` and `ctf` subdirectories.

## Integration points
This file is the build-system entry point for trace exporter plugins under LLDB's plugin tree.

## Risks
If the plugin kind property is changed or omitted, child plugin registration/build metadata can be classified incorrectly. Removing either subdirectory would break the CTF exporter or its shared HTR dependency.

## Test/build signals
CMake configure should include `lldbPluginTraceExporterCommon` and `lldbPluginTraceExporterCTF` targets. Full LLDB builds should register the CTF trace exporter plugin.
