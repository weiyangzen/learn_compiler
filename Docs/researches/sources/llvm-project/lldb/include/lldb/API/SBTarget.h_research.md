# Research: sources/llvm-project/lldb/include/lldb/API/SBTarget.h

## Purpose
`SBTarget` is the primary SB API handle for a debug target. It owns process association, platform/environment, modules, launch/attach/core flows, breakpoints, watchpoints, address resolution, types, values, statistics, traces, source manager, and API mutex access.

## Important APIs/Data Structures
Major APIs include target event helpers, `GetProcess`, statistics controls, `GetPlatform`, `GetEnvironment`, `Install`, `Launch`, `Attach`, `LoadCore`, module add/find/remove/iterate, architecture/triple/ABI metadata, section/module load-address management, global-variable lookup, address resolution, breakpoint and watchpoint creation/management, type lookup, `CreateValueFromExpression`, `EvaluateExpression`, launch info, trace creation/access, and scripted frame providers. It wraps `lldb::TargetSP`.

## Control Flow
A debugger creates targets, then clients configure modules/environment/launch info, launch or attach, resolve addresses, set breakpoints/watchpoints, evaluate expressions, and inspect statistics/traces.

## Dependencies
Includes many SB headers: address, attach info, breakpoint, broadcaster, file spec, launch, module, process, structured data, type/value, watchpoint, and more.

## Integration Points
This is the integration hub for nearly every other header in this work item, including process, module, platform, frame, value, type, source, trace, and synchronization APIs.

## Risks
The surface is large and stateful. Operations depend on target validity, process state, platform, architecture, loaded modules, and debug info. ABI stability is important because many overloads are public.

## Test/Build Signals
Tests should cover target creation, launch/attach/core loading, module and breakpoint/watchpoint management, address resolution, expression evaluation, statistics options, trace APIs, and concurrent access through the API mutex.
