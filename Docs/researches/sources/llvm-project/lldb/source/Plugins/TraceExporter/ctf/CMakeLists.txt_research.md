# Research: sources/llvm-project/lldb/source/Plugins/TraceExporter/ctf/CMakeLists.txt

## Purpose
This CMake file builds the Chrome Trace Format trace exporter plugin and generates its command option definitions.

## Important APIs/data structures
It invokes `lldb_tablegen` to generate `TraceExporterCTFCommandOptions.inc` from `TraceExporterCTFOptions.td`, defines `lldbPluginTraceExporterCTF` as a plugin library from `CommandObjectThreadTraceExportCTF.cpp` and `TraceExporterCTF.cpp`, and adds a dependency on the generated options target.

## Control flow
CMake first defines the TableGen generation step, then creates the plugin target with LLVM Support and LLDB link libraries, including `lldbPluginTraceExporterCommon`.

## Dependencies
The plugin links against `lldbCore`, `lldbSymbol`, `lldbTarget`, `lldbPluginTraceExporterCommon`, and LLVM Support. It depends on generated option definitions before compilation.

## Integration points
The built plugin registers through `TraceExporterCTF::Initialize` and provides the `thread trace export ctf` command.

## Risks
The source list formatting places `CommandObjectThreadTraceExportCTF.cpp` without indentation, which is harmless to CMake but easy to miss in reviews. Missing the `TraceExporterCTFOptionsGen` dependency would cause generated include races.

## Test/build signals
Configure/build should generate `TraceExporterCTFCommandOptions.inc`, compile both CTF source files, link the common HTR library, and produce a loadable LLDB trace exporter plugin.
