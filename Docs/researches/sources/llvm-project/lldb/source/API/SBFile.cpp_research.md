# Research: sources/llvm-project/lldb/source/API/SBFile.cpp

## Purpose
`SBFile.cpp` implements the public file abstraction used by SB APIs for input, output, and error streams.

## Important APIs/Data Structures
The wrapper stores `FileSP m_opaque_sp`. Constructors accept `FileSP`, `FILE *` with mode/ownership, or file descriptor with mode/ownership. APIs include `Read`, `Write`, `Flush`, `Close`, `IsValid`, boolean operators, assignment, and `GetFile`.

## Control Flow
Constructors create `NativeFile` wrappers for C streams or descriptors with the requested open options and ownership. I/O methods validate the file, call private `File` methods, and return `SBError` while reporting byte counts through output parameters.

## Dependencies
Dependencies include `lldb/Host/File`, `NativeFile`, `SBError`, status/error utilities, and instrumentation.

## Integration Points
`SBFile` is used by `SBDebugger` stdio setup, process-event handling, command return objects, and APIs that need file-like transport without exposing LLDB private `FileSP`.

## Risks
Ownership transfer of `FILE *` or descriptors is sensitive; wrong flags can double-close or leak handles. Mode conversion must match desired read/write behavior. Invalid files report errors rather than exceptions.

## Test/Build Signals
Tests should cover construction from `FILE`, fd, and `FileSP`, read/write/flush/close behavior, ownership transfer, invalid file errors, and debugger/command integration.
