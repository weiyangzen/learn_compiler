# Research: sources/llvm-project/lldb/source/Plugins/TraceExporter/ctf/TraceExporterCTFOptions.td

## Purpose
This TableGen file defines command options for `thread trace export ctf`.

## Important APIs/data structures
It defines `--tid`/`-t` with `ThreadIndex` argument to choose a thread index, and required `--file`/`-f` with `Filename` argument to choose the export destination.

## Control flow
There is no direct runtime control flow. LLDB TableGen emits option definitions included by `CommandObjectThreadTraceExportCTF.cpp`, where option parsing stores values in the command options object.

## Dependencies
The file includes `OptionsBase.td` and depends on LLDB's option definition generator.

## Integration points
Generated option definitions drive the CTF export command registered by `TraceExporterCTF`.

## Risks
The option spelling `--tid` suggests a thread ID, while the description and implementation use a thread index. The `--file` option is required, so command tests should verify missing-file diagnostics.

## Test/build signals
Build success requires generation of `TraceExporterCTFCommandOptions.inc`. Command tests should verify help text, required option handling, and parsing of thread index and filename.
