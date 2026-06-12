# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/InferiorCallPOSIX.h

## Purpose
`InferiorCallPOSIX.h` declares LLDB helper APIs for calling POSIX memory-management functions inside the inferior process.

## Important APIs/data structures
The header defines `MmapProt` bit constants (`eMmapProtNone`, `eMmapProtExec`, `eMmapProtRead`, `eMmapProtWrite`) and declares `InferiorCallMmap` and `InferiorCallMunmap`.

## Control flow
Callers provide a `Process`, target addresses and sizes, flags, file descriptor, and offset. `InferiorCallMmap` writes the allocated address through an out parameter and returns success as `bool`.

## Dependencies
It depends on `lldb/lldb-types.h` and forward declarations from `lldb_private`.

## Integration points
The declarations are used by process plugins and expression infrastructure that require inferior-side allocations.

## Risks
The API reports only boolean success, so detailed failure context is lost to callers unless they log around the call. Protection flags must remain consistent with the implementation mapping.

## Test/build signals
Header compile coverage comes from ProcessUtility and callers. Tests should verify allocation, deallocation, failure sentinel handling, and protection flag mapping.
