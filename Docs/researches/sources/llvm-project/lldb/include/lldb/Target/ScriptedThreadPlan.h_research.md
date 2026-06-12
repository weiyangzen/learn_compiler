# Research: sources/llvm-project/lldb/include/lldb/Target/ScriptedThreadPlan.h

## Purpose
`ScriptedThreadPlan.h` defines `ScriptedThreadPlan`, a `ThreadPlan` implemented by script code. It lets LLDB delegate stop/resume/run-state decisions to a scripted class described by `ScriptedMetadata`.

## Important APIs/Data Structures
`ScriptedThreadPlan` inherits `ThreadPlan`. It overrides description, validation, stop decisions, completion (`MischiefManaged`), `WillStop`, stop-others behavior, `DidPush`, staleness, `DoWillResume`, plan-stop explanation, and plan run state.

State includes scripted metadata, error string, script implementation object, cached stop description, `m_did_push`, `m_stop_others`, and a `ScriptedThreadPlanInterfaceSP`.

Helper APIs include `GetScriptInterpreter` and `GetScriptClassName`.

## Control Flow
Construction records the target thread and script metadata. On `DidPush`, the plan initializes or binds to the script implementation. Later thread-plan callbacks ask the script interface whether the plan validates, explains a stop, should stop, is done, is stale, should stop other threads, and what run state to use.

## Dependencies
The header depends on structured data support, script interpreter interfaces, `Process`, `StopInfo`, `Target`, `Thread`, `ThreadPlan`, `ThreadPlanTracer`, `ScriptedMetadata`, `UserID`, and LLDB forward/private declarations.

## Integration Points
This class bridges LLDB's thread plan stack to the scripting subsystem. `Process::RunThreadPlan`, thread stepping commands, and scripted extension points can use it to implement custom stepping or control behavior.

## Risks
Script callbacks can fail, be stale, or perform arbitrary work during sensitive stop/resume handling. Error propagation and cached stop descriptions must remain accurate. `StopOthers` behavior can change process execution semantics and must be honored consistently.

## Test/Build Signals
Tests should cover successful and failing scripted plan creation, validation errors, `DidPush`, stop explanation, `ShouldStop`, completion, staleness, run-state selection, stop-others toggling, and behavior when the script interpreter or class is missing.
