# Research: sources/llvm-project/lldb/source/API/SBBreakpointOptionCommon.h

## Purpose
`SBBreakpointOptionCommon.h` declares the shared callback baton used by breakpoint-related SB API implementation files.

## Important APIs/Data Structures
It declares `lldb::SBBreakpointCallbackBaton`, derived from `lldb_private::TypedBaton<SBBreakpointCallbackBaton>`, storing `SBBreakpointHitCallback m_callback` and `void *m_baton`. It declares the constructor, destructor, and static `PrivateBreakpointHitCallback`.

## Control Flow
The header only declares the adapter contract. Implementations allocate this baton and pass the static callback into private breakpoint options; LLDB later calls the static callback, which retrieves the baton and invokes the user callback.

## Dependencies
It depends on `lldb/API/SBBreakpoint.h`, `lldb/Utility/Baton.h`, and forward declarations for private stoppoint callback context.

## Integration Points
The header is included by `SBBreakpoint.cpp`, `SBBreakpointLocation.cpp`, and `SBBreakpointName.cpp`. It centralizes callback adaptation so those files do not duplicate baton code.

## Risks
This is an internal implementation header under `source/API`, not a public API header. Signature drift in private breakpoint callbacks or public callback typedefs must be reflected here and in the `.cpp`.

## Test/Build Signals
Compile coverage catches signature mismatch. Runtime callback tests through each public breakpoint API are the meaningful behavioral signal.
