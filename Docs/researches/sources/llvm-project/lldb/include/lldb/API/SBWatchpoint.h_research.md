# Research: sources/llvm-project/lldb/include/lldb/API/SBWatchpoint.h

## Purpose
`SBWatchpoint` exposes data watchpoints through the SB API. It includes identity, watched address/size, enablement, hit/ignore counts, condition, type/value kind/spec information, event helpers, and descriptions.

## Important APIs/Data Structures
Methods include validity/equality, `GetError`, `GetID`, `GetHardwareIndex`, `GetWatchAddress`, `GetWatchSize`, `SetEnabled`, `IsEnabled`, `GetHitCount`, `GetIgnoreCount`, `SetIgnoreCount`, `GetCondition`, `SetCondition`, `GetDescription`, `Clear`, static event helpers, `GetType`, `GetWatchValueKind`, `GetWatchSpec`, `IsWatchingReads`, and `IsWatchingWrites`. It wraps `WatchpointSP`.

## Control Flow
Targets or values create watchpoints. Clients configure conditions/ignore counts, listen for watchpoint events, and inspect watchpoint metadata when hit.

## Dependencies
Includes `SBDefines.h` and `SBType.h`; uses errors, streams, events, watchpoint enums, and SWIG bridges.

## Integration Points
Integrated with `SBTarget` watchpoint management, `SBValue::Watch`, process/thread stop reasons, and event systems.

## Risks
Hardware watchpoint availability is limited. Conditions and read/write modes are target-dependent, and watched memory may go out of scope.

## Test/Build Signals
Tests should cover creation/deletion, enable/disable, hit/ignore counts, conditions, event extraction, read/write modes, hardware index reporting, and invalid watchpoints.
