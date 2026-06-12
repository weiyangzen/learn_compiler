# Research: sources/llvm-project/lldb/source/API/SBProcessInfoList.cpp

## Purpose
`SBProcessInfoList.cpp` implements a public list wrapper for platform process enumeration results.

## Important APIs/data structures
`SBProcessInfoList` owns a `ProcessInfoList` in `m_opaque_up`. It supports construction from an internal list, copy/assignment through `clone`, `GetSize`, `Clear`, and `GetProcessInfoAtIndex`.

## Control flow
`GetSize` returns zero for an uninitialized list. `GetProcessInfoAtIndex` asks the internal list for a `ProcessInstanceInfo`, and on success copies it into the output `SBProcessInfo`.

## Dependencies
Dependencies include `ProcessInfoList`, `ProcessInstanceInfo`, `SBProcessInfo`, `Utils::clone`, and instrumentation.

## Integration points
This list is returned by `SBPlatform::GetAllProcesses` and provides indexed process metadata to public API clients.

## Risks
Default construction leaves `m_opaque_up` null, so append-like mutation is not available here. Output `SBProcessInfo` remains unchanged on failed index lookup.

## Test/build signals
Tests should cover default size zero, construction from platform enumeration, index success/failure, copying, assignment, and clear. Build signals are changes to `ProcessInfoList` accessors.
