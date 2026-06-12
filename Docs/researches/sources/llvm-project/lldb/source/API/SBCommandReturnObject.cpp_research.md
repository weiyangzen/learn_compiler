# Research: sources/llvm-project/lldb/source/API/SBCommandReturnObject.cpp

## Purpose
`SBCommandReturnObject.cpp` implements the public result object for LLDB command execution. It stores output, error text/data, status, immediate output streams, and value-object results.

## Important APIs/Data Structures
`SBCommandReturnObjectImpl` either owns a `CommandReturnObject` or aliases an external reference. Public APIs expose command/output/error strings, sizes, structured error data, status, success/result flags, description, output/error flushing, immediate files, message/error appenders, formatted printing, `SetError`, and `GetValues`.

## Control Flow
Constructors create owned results or wrappers over private references. Copying clones the implementation. Output and error getters use `ConstString` to return stable C strings. `PutOutput`/`PutError` write to `FILE`, `FileSP`, or `SBFile`. `GetValues` wraps each private value object in an `SBValue`.

## Dependencies
Dependencies include `CommandReturnObject`, `SBError`, `SBFile`, `SBStream`, `SBStructuredData`, `SBValue`, `SBValueList`, `NativeFile`, `Status`, and `Utils::clone`.

## Integration Points
Command interpreter APIs fill this object, command plugins receive it, and debugger command handling flushes it to debugger output/error files. It is the main public bridge for command results and value-object command output.

## Risks
The wrapper may alias an external private `CommandReturnObject`; lifetime and ownership are tracked manually. `operator bool()` always returns true for ABI stability, so it is not a validity check. Immediate output streams change whether buffered getters should return text.

## Test/Build Signals
Tests should cover owned and borrowed results, command execution status, output/error buffering and file writes, immediate output behavior, structured error data, `SetError`, `Printf`, and value list extraction.
