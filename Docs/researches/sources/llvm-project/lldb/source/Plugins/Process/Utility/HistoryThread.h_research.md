# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/HistoryThread.h

## Purpose
`HistoryThread.h` declares a `Thread` subclass for historical backtraces. It lets LLDB expose previous execution points as thread-like objects.

## Important APIs/data structures
`HistoryThread` overrides register-context creation, stack-frame access, stop-info handling, queue/name accessors, and extended-backtrace token APIs. Fields include `m_framelist_mutex`, `m_framelist`, `m_pcs`, `m_extended_unwind_token`, names, originating thread ID, and queue ID.

## Control flow
The class presents immutable saved PCs through thread interfaces. Stop refresh and stop-info calculation are no-ops because the object is synthetic.

## Dependencies
It depends on LLDB `Thread`, `StackFrameList`, `ExecutionContextScope`, `Broadcaster`, `Event`, and `UserID` headers.

## Integration points
Extended backtrace and history providers instantiate this class when they need a stack UI backed by recorded PCs.

## Risks
Thread-like APIs can imply live execution state that does not exist. Callers must account for synthetic register contexts and lack of live stop information.

## Test/build signals
Compile coverage comes from ProcessUtility. Behavioral tests should assert historical threads return stable names, queues, frames, and register contexts.
