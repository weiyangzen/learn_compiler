# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTCollector.cpp

## Purpose
Implements the top-level Linux Intel Processor Trace collector. It routes remote trace start/stop/state/data requests to per-thread or process-wide tracing strategies and coordinates trace state with process stop/resume events.

## Important APIs/data structures
`IntelPTCollector` owns a `NativeProcessProtocol`, an `IntelPTThreadTraceCollection` for explicit thread tracing, and an optional `IntelPTProcessTrace` strategy. It consumes `TraceIntelPTStartRequest`, `TraceStopRequest`, and `TraceGetBinaryDataRequest`, and produces `TraceIntelPTGetStateResponse` JSON.

## Control flow
`TraceStart` branches between process tracing and individual thread tracing. Process tracing can use per-CPU `IntelPTMultiCoreTrace` with TSC enabled and optional cgroup filtering, or `IntelPTPerThreadProcessTrace` over current process threads. Individual thread tracing rejects threads already covered by process tracing and otherwise starts traces in the thread collection. `TraceStop` clears process tracing or stops named tids. `GetState` merges process-trace state, thread-trace state, `/proc/cpuinfo`, and TSC conversion warnings.

## Dependencies
The implementation depends on Linux perf helpers, procfs CPU info, Intel PT packet structures, LLVM JSON/Error utilities, and file-system inspection of `/proc/<pid>/cgroup` and `/sys/fs/cgroup`. `LoadPerfTscConversionParameters` is required for per-CPU trace correlation.

## Integration points
`NativeProcessLinux` calls this object for remote trace packets and for process/thread lifecycle hooks. It delegates actual tracing to `IntelPTSingleBufferTrace`, `IntelPTThreadTraceCollection`, `IntelPTPerThreadProcessTrace`, and `IntelPTMultiCoreTrace`.

## Risks
Process tracing and explicit thread tracing are mutually constrained; stale trace state can produce user-facing errors. Cgroup descriptor caching is process-global inside the helper, so behavior depends on the first successful lookup. Per-CPU tracing requires TSC conversion and may fail on systems without suitable perf permissions or Intel PT support.

## Test/build signals
Useful tests include `TraceSupported`, process trace start/stop, per-thread trace start/stop, mixed-mode rejection, binary data routing for CPU and tid requests, and state responses when TSC conversion fails but tracing state is otherwise available.
