# Research: sources/llvm-project/lldb/include/lldb/Host/HostInfoBase.h

## Purpose
Declares the platform-independent base API and cached state for host information queries.

## Important APIs/Data Structures
`HostInfoBase` with initialization/termination, host architecture/triple queries, OS/version/distribution queries, program/file/path lookup helpers, shared library extension, support/user/cache/temp directories, and LLDB path constants.

## Control Flow
The selected platform `HostInfo` initializes base state, then callers query cached or computed host information. Static helper methods route through implementation-specific hooks where needed.

## Dependencies
Uses `Architecture`, `FileSpec`, `UserIDResolver`, LLVM version/triple/string types, and optional/path-oriented state.

## Integration Points
Foundation beneath `HostInfo.h` and host/path discovery across LLDB startup, plugin loading, module search, and diagnostics.

## Risks
Static cached state and initialization order are sensitive. Path and architecture answers must reflect the running host, not the debug target. User ID resolver lifetime affects ownership/name lookups.

## Test/Build Signals
Tests should cover initialize/terminate, path getters, architecture/triple reporting, shared library extension, distribution/version reporting, and resolver substitution.
