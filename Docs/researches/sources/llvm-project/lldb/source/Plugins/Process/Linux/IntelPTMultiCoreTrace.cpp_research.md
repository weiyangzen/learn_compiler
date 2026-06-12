# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTMultiCoreTrace.cpp

## Purpose
Implements the per-CPU Intel PT process-tracing strategy. It traces all available logical cores and pairs each Intel PT aux buffer with a context-switch perf event so consumers can correlate CPU trace data with target threads.

## Important APIs/data structures
The central container is a `DenseMap<cpu_id_t, pair<IntelPTSingleBufferTrace, PerfEvent>>`. `StartOnAllCores` builds this map. `GetState` reports traced threads, per-CPU Intel PT buffer sizes, context-switch buffer sizes, and whether cgroup filtering is active.

## Control flow
Startup queries available logical core IDs, checks total requested buffer size against the process limit, creates one disabled Intel PT trace per core, then creates a context-switch trace grouped with that core trace. `ProcessWillResume` resumes all core traces, and `ProcessDidStop` pauses them. Binary data requests are served by CPU id and data kind.

## Dependencies
The file depends on `IntelPTSingleBufferTrace`, perf context-switch trace creation, procfs logical core discovery, `NativeProcessProtocol` thread enumeration, and LLVM error utilities.

## Integration points
`IntelPTCollector` creates this strategy for per-CPU process tracing. The strategy implements the `IntelPTProcessTrace` interface, so new thread notifications are accepted automatically if the tid belongs to the process, while stopping an individual thread is rejected.

## Risks
Perf permissions can prevent creating per-core events; errors are augmented with a `perf_event_paranoid` hint for Intel PT trace creation. Buffer limit checks multiply core count by requested trace size, so high-core systems can fail quickly. Per-core tracing depends on pause/resume hooks being called at process boundaries.

## Test/build signals
Tests should cover buffer-limit rejection, per-core state shape, CPU binary data retrieval, unsupported CPU id errors, individual-thread stop rejection, and lifecycle pause/resume logging paths.
