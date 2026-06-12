# Research: sources/llvm-project/lldb/source/Plugins/TraceExporter/ctf/CommandObjectThreadTraceExportCTF.h

## Purpose
This header declares the parsed LLDB command object for exporting a thread trace in Chrome Trace Format.

## Important APIs/data structures
`CommandObjectThreadTraceExportCTF` derives from `CommandObjectParsed` and owns a nested `CommandOptions` class. `CommandOptions` derives from `Options` and stores `m_thread_index` plus `m_file`, while overriding option parsing lifecycle methods.

## Control flow
The constructor wires command name, help text, syntax, and execution requirements: process required, target API lock attempted, process launched and paused, and process traced. `DoExecute` performs the actual export in the implementation file.

## Dependencies
The header depends on `TraceExporterCTF.h`, LLDB command interpreter/return object/options types, and C++ optional/string.

## Integration points
The CTF trace exporter plugin registers this command through `PluginManager`, making it available under `thread trace export ctf`.

## Risks
The command requirements are strict; export cannot run unless the process is paused and traced. The stored option field name `m_thread_index` is clearer than the user option spelling `--tid`, which can cause confusion when modifying help text.

## Test/build signals
Build success requires generated option definitions and LLDB command headers. Command registration tests should confirm the command appears only when the CTF exporter plugin is enabled.
