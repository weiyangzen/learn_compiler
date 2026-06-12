# Research: sources/llvm-project/lldb/include/lldb/API/SBCommandReturnObject.h

## Purpose
`SBCommandReturnObject` is the public container for command execution results. It stores command text, output, errors, structured error data, status, messages, warnings, immediate output/error sinks, and returned values.

## Important APIs and Data Structures
Key methods include `GetCommand`, `GetOutput`, `GetError`, `GetErrorData`, `PutOutput`, `PutError`, output/error size accessors, `Clear`, status setters/getters, `Succeeded`, `HasResult`, `AppendMessage`, `AppendWarning`, immediate output/error file setters, `PutCString`, `Printf`, `SetError`, and `GetValues`. It wraps `SBCommandReturnObjectImpl`.

## Control Flow
Command APIs fill this object while executing commands. Clients inspect output/error/status, stream buffered output to files, or configure immediate output before running commands.

## Dependencies
The header includes `<cstdio>`, `<memory>`, and `SBDefines.h`. It references `SBFile`, `SBError`, `SBStream`, `SBStructuredData`, `SBValueList`, private command-return objects, plugin implementations, and Python bridge.

## Integration Points
It is used by `SBCommandInterpreter`, `SBOptions`, command plugins, and scripting bridges. It is the main boundary between command execution and API clients.

## Risks
Immediate output files change buffering semantics; callers may see empty buffered output when immediate output is active. Deprecated `FILE *` APIs coexist with `SBFile`/`FileSP`. Rvalue operations are intentionally avoided for reproducer compatibility.

## Test/Build Signals
Tests should run successful and failing commands, inspect status, output, error data, immediate output behavior, appended warnings/messages, and returned values. Header compile and binding tests are signals.
