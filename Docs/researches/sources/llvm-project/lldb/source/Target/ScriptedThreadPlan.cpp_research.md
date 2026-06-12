# Research: sources/llvm-project/lldb/source/Target/ScriptedThreadPlan.cpp

## Purpose
`ScriptedThreadPlan.cpp` implements LLDB thread plans whose behavior is provided by a script interpreter, primarily Python. It bridges `ThreadPlan` lifecycle methods to a `ScriptedThreadPlanInterface` plugin object.

## Important APIs and Data Structures
- `ScriptedThreadPlan(Thread &, const ScriptedMetadata &)` creates a `ThreadPlan::eKindPython` plan and requests a scripted interface from the process target's debugger script interpreter.
- `m_scripted_metadata` stores class and arguments for plugin object creation.
- `m_interface` owns the interpreter-facing method bridge.
- `m_implementation_sp` stores the script-side object after `DidPush`.
- `m_did_push`, `m_stop_others`, `m_error_str`, and `m_stop_description` track lifecycle and diagnostics.
- `ValidatePlan`, `DidPush`, `ShouldStop`, `IsPlanStale`, `DoPlanExplainsStop`, `MischiefManaged`, `GetPlanRunState`, and `GetDescription` map core thread-plan operations to script calls.

## Control Flow
Construction obtains the script interpreter, creates the scripted thread-plan interface, and marks the plan controlling, discardable, and non-private. The script object is intentionally created in `DidPush`, allowing scripted constructors to push other plans. `ValidatePlan` accepts pre-push plans but reports construction errors after push. Runtime callbacks log the scripted class name, call the corresponding interface method when an implementation exists, log interface errors, and mark the plan incomplete on failures. `MischiefManaged` caches the stop description before releasing the script object. Resume clears the cached stop description.

## Dependencies
- `ThreadPlan` provides the plan stack contract and completion/voting behavior.
- `Debugger`, `CommandInterpreter`, `ScriptInterpreter`, and `ScriptedThreadPlanInterface` provide scripting integration.
- `Process`, `Target`, `Thread`, and `RegisterContext` provide execution context.
- `LLDBLog` and `State` support diagnostics and run-state decisions.

## Integration Points
- Python/scripted stepping features instantiate this plan with metadata naming a script class.
- Thread-plan stacks call these overrides during stop/resume/plan-completion decisions.
- Script interpreter plugins implement the actual stop, stale, explains-stop, run-state, and stop-description behavior.

## Risks
- Error handling is partly FIXME-based in the constructor; failures mark the plan incomplete but do not always surface detailed status immediately.
- Defaults are permissive: absent implementation often returns true for stop/stale/explains-stop, which can complete or halt plans unexpectedly.
- `GetScriptClassName` reads metadata from the interface, not directly from construction metadata, so missing interface state reports `<unknown>`.
- Script object lifetime ends in `MischiefManaged`; later description relies on cached text.

## Test/Build Signals
- Tests should cover interpreter absence, interface creation failure, script object creation errors, and each callback returning success/error.
- Integration tests should verify scripted plans can push nested plans during construction/`DidPush`.
- Logging and description tests should verify fallback descriptions and cached stop descriptions after implementation teardown.
