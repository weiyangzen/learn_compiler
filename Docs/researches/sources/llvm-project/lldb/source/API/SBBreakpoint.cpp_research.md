# Research: sources/llvm-project/lldb/source/API/SBBreakpoint.cpp

## Purpose
`SBBreakpoint.cpp` implements the public breakpoint object and breakpoint-list helper. It exposes breakpoint identity, locations, options, callbacks, names, serialization, event decoding, and hardware-breakpoint selection.

## Important APIs/Data Structures
`SBBreakpoint` stores a weak `BreakpointSP` (`m_opaque_wp`) and resolves it through `GetSP()`. It manipulates `Breakpoint`, `BreakpointLocation`, `BreakpointOptions`, `ThreadSpec`, `StopCondition`, and `Breakpoint::BreakpointEventData`. `SBBreakpointListImpl` stores a weak target plus breakpoint ids to provide list semantics.

## Control Flow
Most mutating methods lock `bkpt_sp->GetTarget().GetAPIMutex()` before updating breakpoint state. Address lookup resolves load addresses through the target, falling back to raw addresses. Callback setters install either a C callback via `SBBreakpointCallbackBaton` or script callbacks through the target debugger's `ScriptInterpreter`. Name APIs delegate to target breakpoint-name management.

## Dependencies
The file depends on breakpoint internals, target/process/thread types, `SBBreakpointLocation`, `SBTarget`, `SBEvent`, `SBStringList`, `SBStructuredData`, `SBError`, `SBBreakpointOptionCommon`, and LLVM helpers such as `isa` and `is_contained`.

## Integration Points
Breakpoint APIs are used by `SBTarget` breakpoint creation and debugger event consumers. Script callbacks integrate with LLDB's script interpreter. Structured serialization feeds save/restore and external tooling. Event helpers decode breakpoint events received through `SBListener`.

## Risks
Weak ownership means a public breakpoint can become invalid after target deletion or breakpoint removal. API mutex discipline is critical. `AddLocation` only works for scripted resolvers and must pass the search filter. `SBBreakpointListImpl::AppendIfUnique` appears to return `false` when the id is not already contained, which is a risky uniqueness edge worth testing.

## Test/Build Signals
Coverage should include option setters/getters, location lookup by id/address, callbacks, script callback error paths, names, event extraction, hardware toggle, invalid weak pointers, and breakpoint-list append/unique behavior. Build signals include private breakpoint API and `SBBreakpointOptionCommon` compatibility.
