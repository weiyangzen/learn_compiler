# Research: sources/llvm-project/lldb/source/Plugins/Protocol/MCP/Tool.cpp

## Purpose
Implements MCP command execution and debugger listing tools.

## Important APIs and Data Structures
Defines `CommandToolArguments`, `fromJSON`, `createTextResult`, `to_uri`, `CommandTool::Call`, `CommandTool::GetSchema`, and `DebuggerListTool::Call`. `CommandTool` accepts an optional debugger ID/URI and command string.

## Control Flow
`CommandTool::Call` validates JSON arguments, resolves the debugger from `lldb-mcp://debugger/<id>`, a bare ID, or the first available debugger, then executes the command through `CommandInterpreter::HandleCommand`. Output and error streams are combined into one text result and `isError` reflects command success. `DebuggerListTool` enumerates debuggers and returns Markdown-style lines with debugger URIs.

## Dependencies
Depends on `Debugger`, `CommandInterpreter`, `CommandReturnObject`, MCP protocol types, URI parser include, LLVM JSON/string/error utilities, and LLDB lazy bool values.

## Integration Points
Exposes LLDB command execution to MCP clients and provides debugger selection data for later command calls.

## Risks
The command tool can execute arbitrary LLDB commands; the source has a FIXME to disallow selected commands and aliases. Empty missing command fields are accepted by the optional mapper and may execute as empty commands. Debugger URI parsing consumes a fixed scheme prefix.

## Test/Build Signals
Tests should cover non-JSON args, malformed debugger specifiers, no debuggers, default debugger selection, successful command output, command errors, schema contents, and debugger-list output.
