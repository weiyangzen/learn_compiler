# Research: sources/llvm-project/lldb/include/lldb/API/SBThreadPlan.h

## Purpose
`SBThreadPlan` exposes LLDB thread plans, which drive stepping and scripted execution behavior for a thread. It lets clients inspect plan state and queue additional plans.

## Important APIs/Data Structures
Methods include `GetStopReason`, stop reason data access, `GetThread`, assignment, `GetDescription`, `SetPlanComplete`, `IsPlanComplete`, `IsPlanStale`, `IsValid`, `GetStopOthers`, `SetStopOthers`, `QueueThreadPlanForRunToAddress`, and `QueueThreadPlanForStepScripted`. It wraps `ThreadPlanSP`.

## Control Flow
Thread APIs or internals create plans. Clients can mark plans complete, inspect validity/staleness, control whether other threads stop, and queue nested run-to-address or scripted plans.

## Dependencies
Includes `SBDefines.h` and `<cstdio>`; uses `SBThread`, `SBError`, stream/file sinks, addresses, structured data, and script objects.

## Integration Points
Integrated with `SBThread` stepping, script interpreters, Python SWIG bridge, and structured-data arguments for scripted plans.

## Risks
Thread plans are tightly coupled to process execution state. Stale or completed plans must not be reused, and scripted plans depend on language/runtime availability.

## Test/Build Signals
Tests should cover plan validity, stale/completed transitions, stop-others behavior, run-to-address queuing, scripted plan queuing, and descriptions.
