# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTPerThreadProcessTrace.h

## Purpose
Declares the per-thread process-tracing strategy for Intel PT on Linux.

## Important APIs/data structures
`IntelPTPerThreadProcessTrace` derives from `IntelPTProcessTrace`. It owns an `IntelPTThreadTraceCollection` and a copy of trace parameters used to trace later-created threads consistently with the original process trace request.

## Control flow
Creation is funneled through static `Start`, which receives the currently alive tids. The process-trace virtual methods then delegate thread membership, start/stop, state construction, and binary data access to the collection.

## Dependencies
The header depends on the process trace interface, single-buffer trace type, thread trace collection, LLDB thread types, trace request/response structures, and LLVM `Expected`.

## Integration points
`IntelPTCollector` selects this class when a process trace is requested without per-CPU tracing. `NativeProcessLinux` indirectly uses it through collector thread lifecycle notifications.

## Risks
This strategy consumes one buffer per traced thread, making process buffer limits important. Future thread tracing must use the retained request exactly, or state and buffer expectations can diverge.

## Test/build signals
Compilation checks the implementation satisfies all pure virtual `IntelPTProcessTrace` methods. Runtime tests should confirm new-thread tracing and destroyed-thread cleanup behave the same as explicit collection operations.
