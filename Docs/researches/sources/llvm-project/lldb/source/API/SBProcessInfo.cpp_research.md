# Research: sources/llvm-project/lldb/source/API/SBProcessInfo.cpp

## Purpose
`SBProcessInfo.cpp` implements a public value wrapper for process instance metadata discovered from platforms or active processes.

## Important APIs/data structures
`SBProcessInfo` owns `ProcessInstanceInfo` through `m_opaque_up`. APIs include lazy `ref`, `SetProcessInfo`, validity, process name, executable file, process/user/group IDs, effective IDs, parent process ID, architecture triple, argument count, and argument lookup.

## Control flow
The object is empty until `SetProcessInfo` or `ref()` initializes it. Getters return null, invalid IDs, `UINT32_MAX`, false, or zero when no process info exists. String results are constified through `ConstString`.

## Dependencies
Dependencies include `ProcessInstanceInfo`, `Args`, `ArchSpec`, `SBFileSpec`, `Utils::clone`, and instrumentation.

## Integration points
`SBProcessInfo` is filled by `SBProcess::GetProcessInfo` and `SBProcessInfoList`, especially from platform process enumeration.

## Risks
The wrapper distinguishes invalid object from valid-but-empty process data only coarsely. Argument and name pointers are pooled strings, not owned buffers. `ref()` creates a default instance, which makes `IsValid` true even before meaningful process data has been set.

## Test/build signals
Tests should cover default invalid state, lazy ref behavior, ID validity flags, executable file, triple handling, and argument retrieval. Build signals include `ProcessInstanceInfo` field or `Args` API changes.
