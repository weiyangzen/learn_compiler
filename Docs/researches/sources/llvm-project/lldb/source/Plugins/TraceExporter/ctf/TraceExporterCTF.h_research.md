# Research: sources/llvm-project/lldb/source/Plugins/TraceExporter/ctf/TraceExporterCTF.h

## Purpose
This header declares the Chrome Trace Format trace exporter plugin class.

## Important APIs/data structures
`TraceExporterCTF` derives from `TraceExporter` and declares `CreateInstance`, `GetPluginName`, `Initialize`, `Terminate`, and `GetPluginNameStatic`, returning the static plugin name `ctf`.

## Control flow
The header defines the plugin interface surface. Runtime registration and instance creation are implemented in the `.cpp` file.

## Dependencies
It depends on LLDB's `TraceExporter` base class and LLVM string/error types through that interface.

## Integration points
The class is registered with `PluginManager` as a trace exporter and owns the plugin identity used by LLDB command and exporter lookup paths.

## Risks
The comment notes the exporter is still in development, so interface stability and output completeness may be limited. Behavior currently depends heavily on the separate command and HTR implementation.

## Test/build signals
Build success requires the base `TraceExporter` interface. Plugin tests should instantiate by name and confirm `GetPluginName` returns `ctf`.
