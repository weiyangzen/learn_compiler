# Research: sources/llvm-project/lldb/include/lldb/Interpreter/Interfaces/ScriptedThreadPlanInterface.h

## Purpose
Declares the scripting bridge for scripted thread plans.

## Important APIs and Data Structures
`ScriptedThreadPlanInterface` exposes `ExplainsStop`, `ShouldStop`, `IsStale`, `GetRunState`, and `GetStopDescription` using LLVM expected/error results.

## Control Flow
Thread-plan scheduling calls into the script at stop points to decide whether the plan owns the stop, should complete, is stale, or wants a run state.

## Dependencies
Depends on `ScriptedInterface`, LLDB target/process/thread/frame value types, `StructuredData`, `Status`, LLVM `Expected`/`Error`, and shared pointer typedefs according to the specific interface.

## Integration Points
Integrates LLDB core objects with language-specific script interpreter backends, allowing Python or another scripting runtime to implement debugger behavior behind a stable C++ facade.

## Risks
Thread plans affect execution control directly. Wrong defaults or script errors can cause unexpected continues, stops, or stale plans.

## Test/Build Signals
Signals include scripted process/thread/frame/breakpoint/platform tests, Python-enabled LLDB builds, and API tests that instantiate scripted plugins through command or SB interfaces.
