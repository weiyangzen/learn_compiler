# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTMultiCoreTrace.h

## Purpose
Declares the `IntelPTProcessTrace` implementation that traces a process by tracing all CPU cores.

## Important APIs/data structures
`IntelPTMultiCoreTrace` aliases `ContextSwitchTrace` to `PerfEvent` and stores a map from CPU id to Intel PT trace plus context-switch trace. Public methods implement process-trace state, per-core iteration, lifecycle pause/resume, thread coverage checks, and binary data dispatch.

## Control flow
Construction is private and reached through `StartOnAllCores`, ensuring all core traces are created consistently. Two `ForEachCore` overloads support operations that need only Intel PT buffers and operations that also need context-switch perf events.

## Dependencies
The header depends on the abstract `IntelPTProcessTrace`, `IntelPTSingleBufferTrace`, `NativeProcessProtocol`, trace packet definitions, LLDB CPU/thread types, and LLVM error support.

## Integration points
The class is selected by `IntelPTCollector` when a process-level request asks for per-CPU tracing. Its `GetState` output feeds the remote trace state response, and `TryGetBinaryData` feeds remote binary data packets.

## Risks
Because all process threads are considered traced automatically, thread membership must come from `NativeProcessProtocol`. The class assumes all underlying perf events for each core are part of the same event group.

## Test/build signals
Build signals include successful compilation of `PerfEvent` move storage inside `DenseMap`. Runtime signals include correct state for every available core and correct handling of cgroup-filtered versus unfiltered traces.
