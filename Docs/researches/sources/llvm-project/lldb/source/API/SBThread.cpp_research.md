# Research: sources/llvm-project/lldb/source/API/SBThread.cpp

## Purpose

`SBThread.cpp` implements public thread inspection and control for LLDB. It wraps a private thread object, exposes stop information, stack frames, stepping, suspension/resume, exception helpers, scripted plans, and formatted descriptions.

## Important APIs and Data Structures

- `SBThread` stores a thread implementation object that yields `ThreadSP` through `GetSP()` and raw `Thread *` through `get()`/`operator->()`.
- Stop APIs include `GetStopReason()`, stop-reason data access, extended JSON, stop descriptions, return values, and signal info.
- Execution APIs include `StepOver()`, `StepInto()`, `StepOut()`, `StepOutOfFrame()`, `StepInstruction()`, `RunToAddress()`, `StepOverUntil()`, scripted thread plans, `JumpToLine()`, `ReturnFromFrame()`, and expression unwind.
- State APIs expose thread IDs, index IDs, names, queue data, suspension, stopped state, process access, and function-call safety.
- Frame APIs include frame count, indexed frames, frame lists, selected frame get/set, and event extraction helpers.

## Control Flow

Most public methods request a `StoppedExecutionContext` from the wrapper, which validates that the process/thread state permits inspection or mutation. Queries then read from the private thread, stop info, queue, frame list, or process. Stepping methods create the appropriate private `ThreadPlan`, configure run mode and ranges, queue the plan, and call a shared resume path. Methods that alter execution return or fill `SBError` with private `Status` or LLVM error text.

## Dependencies

The file depends on SB wrappers for addresses, debugger, events, files, formats, frames, processes, streams, structured data, symbol contexts, thread collections, plans, and values. Private dependencies include breakpoints, debugger/command interpreter, compile units, symbol contexts, process, queue, stop info, system runtime, target, thread, multiple `ThreadPlan` subclasses, state utilities, structured data, and value objects.

## Integration Points

`SBThread` connects `SBProcess` stop events to frame inspection and execution control. It creates `SBThreadPlan` objects, returns `SBFrame`/`SBFrameList`, interacts with `SystemRuntime` for extended backtraces and exceptions, and uses target/process state to resume or inspect safely. Event helpers allow listeners to recover thread and frame objects from LLDB events.

## Risks

Thread APIs are highly state-sensitive; many operations require a stopped process and a live thread. Stepping plan construction must use correct ranges, symbol contexts, and run modes or it can resume unexpectedly or stop the wrong threads. Frame and stop-info data can become stale across resumes. Scripted thread plans depend on structured-data dictionaries and interpreter-side class names. Returning neutral values for invalid contexts makes caller-side validity checks important.

## Test/Build Signals

Runtime signals include API tests for all stepping modes, stop-reason data, selected frames, queue metadata, suspension/resume, jump-to-line, return-from-frame, scripted plans, and exception backtraces. Build signals come from compatibility with `StoppedExecutionContext`, private `ThreadPlan` constructors, and event/thread wrapper APIs.
