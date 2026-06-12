# Research: sources/llvm-project/lldb/source/Plugins/TraceExporter/common/CMakeLists.txt

## Purpose
This CMake file defines the shared trace exporter common library containing hierarchical trace representation support.

## Important APIs/data structures
It declares `lldbPluginTraceExporterCommon` from `TraceHTR.cpp` and links it against `lldbCore` and `lldbTarget`.

## Control flow
At build generation time, CMake creates a non-plugin LLDB library target that can be linked by concrete exporter plugins such as CTF.

## Dependencies
The target depends on LLDB core and target libraries, matching `TraceHTR.cpp` use of `ConstString`, target/process/thread, trace cursor, and JSON/file output support.

## Integration points
`TraceExporter/ctf/CMakeLists.txt` links this common library into `lldbPluginTraceExporterCTF`.

## Risks
Missing dependencies can surface as link errors when `TraceHTR` uses LLDB target or symbol APIs. Adding more common exporter code may require updating this link list.

## Test/build signals
Build success should produce `lldbPluginTraceExporterCommon` and allow the CTF exporter target to link cleanly.
