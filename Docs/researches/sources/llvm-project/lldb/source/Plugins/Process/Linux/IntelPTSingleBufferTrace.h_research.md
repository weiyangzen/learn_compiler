# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTSingleBufferTrace.h

## Purpose
Declares the single-buffer Intel PT trace wrapper used as the primitive for Linux thread and CPU tracing.

## Important APIs/data structures
The file exposes `GetIntelPTOSEventType` and `IntelPTSingleBufferTrace`. The class provides static `Start`, binary data access, IPT trace reads, size reporting, pause/resume operations, and access to the underlying `PerfEvent`.

## Control flow
Instances are constructed only through `Start`, which binds the trace to an optional tid, optional CPU id, optional disabled initial state, and optional cgroup file descriptor. Consumers later pause or resume collection and request trace bytes through `GetIptTrace` or remote-protocol binary data routing.

## Dependencies
The header depends on `Perf.h`, LLDB Intel PT trace packet definitions, LLDB ids, LLVM error support, and optional ownership semantics.

## Integration points
`IntelPTThreadTraceCollection` owns these for thread tracing. `IntelPTMultiCoreTrace` owns one per CPU and groups each with a context-switch perf event. The collector's support probe depends on the free function declared here.

## Risks
The object owns a live perf event, so move semantics and lifetime determine when tracing resources are released. Callers must choose tid and CPU id combinations that match Linux perf semantics.

## Test/build signals
Compile coverage should verify the class is movable into LLVM containers. Runtime signals include successful start, correct buffer size reporting, and stable data retrieval while tracing is paused or resumed.
