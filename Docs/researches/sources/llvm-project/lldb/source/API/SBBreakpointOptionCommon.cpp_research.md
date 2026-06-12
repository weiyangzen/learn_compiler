# Research: sources/llvm-project/lldb/source/API/SBBreakpointOptionCommon.cpp

## Purpose
`SBBreakpointOptionCommon.cpp` provides shared callback plumbing for public breakpoint, breakpoint-location, and breakpoint-name APIs.

## Important APIs/Data Structures
The central type is `SBBreakpointCallbackBaton`, a `Baton` subclass that stores an `SBBreakpointHitCallback` and user baton pointer. Its static `PrivateBreakpointHitCallback` adapts LLDB private breakpoint callback arguments into SB wrapper objects.

## Control Flow
When a breakpoint callback fires, the private callback receives a `StoppointCallbackContext`, breakpoint id, and location id. It wraps the private execution context in `SBProcess`, `SBThread`, and `SBBreakpointLocation` context as needed, then invokes the user callback and returns its boolean decision to LLDB.

## Dependencies
The file depends on public SB breakpoint/process/thread wrappers, `BreakpointLocation`, `StoppointCallbackContext`, and `Baton`.

## Integration Points
`SBBreakpoint`, `SBBreakpointLocation`, and `SBBreakpointName` install this baton when users call `SetCallback`. It is the ABI adapter between C-style SB callbacks and LLDB private stoppoint machinery.

## Risks
The callback baton stores an opaque user pointer without ownership semantics. Callback execution depends on valid process/thread/location context at stop time. Any mismatch between private callback signatures and SB wrapper construction can break user callbacks.

## Test/Build Signals
Tests should install callbacks at breakpoint, location, and name levels; verify baton pointer delivery; and check callback return values affect stop behavior. Build signals come from private callback signature or `Baton` API changes.
