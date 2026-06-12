# Research: sources/llvm-project/lldb/include/lldb/API/SBThread.h

## Purpose
`SBThread` exposes one process thread through the SB API. It covers stop reasons, identity, queue association, stepping/running, frame access, suspension, events, extended backtraces, current exception data, and status descriptions.

## Important APIs/Data Structures
Core APIs include `GetQueue`, stop reason/data/description methods, thread IDs and names, queue info, stepping variants (`StepOver`, `StepInto`, `StepOut`, `StepInstruction`), scripted thread plans, `JumpToLine`, `RunToAddress`, `ReturnFromFrame`, suspend/resume, frame access, event helpers, `GetProcess`, descriptions/status, extended backtrace APIs, `GetCurrentException`, `SafeToCallFunctions`, and `GetSiginfo`. It wraps `ThreadSP`.

## Control Flow
`SBProcess` returns threads. Clients inspect stop state, select frames, queue stepping plans or run-control operations, and consume thread events.

## Dependencies
Includes `SBDefines.h` and `<cstdio>`; uses frame, process, queue, value, error, stream, structured data, and thread plan types.

## Integration Points
Central to `SBProcess`, `SBFrame`, `SBThreadPlan`, queues, event systems, and exception/backtrace features.

## Risks
Thread state changes asynchronously with process execution. Stepping APIs can run code, interact with breakpoints, and depend on source/debug info. Suspended state and selected frames require care.

## Test/Build Signals
Tests should cover stop reasons, stepping modes, frame enumeration, suspend/resume, event extraction, extended backtraces, exception APIs, and scripted thread plan queuing.
