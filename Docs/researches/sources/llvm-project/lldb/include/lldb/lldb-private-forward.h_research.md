# Research: sources/llvm-project/lldb/include/lldb/lldb-private-forward.h

## Purpose
`lldb-private-forward.h` provides a small forward-declaration set for native-process support types that are private to LLDB.

## Important APIs/Data Structures
The file declares `NativeProcessProtocol`, `NativeRegisterContext`, `NativeThreadProtocol`, `ResumeActionList`, and `UnixSignals` in namespace `lldb_private`.

## Control Flow
There is no runtime behavior. The header only opens the namespace, declares classes, and closes the include guard.

## Dependencies
It has no includes and therefore no direct external dependency.

## Integration Points
Consumers can reference native debugging protocol objects by pointer or reference without including their full headers. This supports separation between generic LLDB code and native process implementations.

## Risks
Because this file has no definitions, users must not require object size, inheritance, or methods from these types. Adding includes would reduce the value of the file and increase compile coupling.

## Test/Build Signals
Build errors involving incomplete native protocol types indicate a consumer needs the defining header instead of this forward header. Successful builds of native process plugins are the primary validation signal.
