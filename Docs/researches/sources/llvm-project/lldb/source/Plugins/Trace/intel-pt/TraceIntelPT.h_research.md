# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPT.h

## Purpose
This header declares the `TraceIntelPT` plugin class, its public LLDB trace interface, Intel PT-specific start/read helpers, plugin property accessors, and private construction/decoding machinery for live and postmortem traces.

## Important APIs/data structures
Important declarations include `PluginProperties`, `CreateInstanceForTraceBundle`, `CreateInstanceForLiveProcess`, `CreateInstanceForPostmortemTrace`, `Start` overloads for process and thread tracing, `OnThreadBufferRead`, `GetCPUInfo`, `GetPerfZeroTscConversion`, `GetTimer`, `GetThreadTimer`, `GetGlobalTimer`, and `TraceMode`. The class inherits from `Trace` and relies on forward-declared `TraceIntelPTSP`, `ThreadDecoder`, `TraceIntelPTMultiCpuDecoder`, and JSON bundle structs.

## Control flow
The public interface lets LLDB instantiate traces, expose start commands, save bundles, create cursors, dump trace info, refresh live process state, and decide whether a TID is traced. Private helpers perform CPU info retrieval, postmortem construction, decoding, global beginning-of-time discovery, and JSON trace-info output. The `TraceIntelPTBundleLoader` friendship allows loader code to call the private postmortem factory.

## Dependencies
The header includes Intel PT task timing, thread decoding, bundle loading, multi-CPU decoding, `FileSpec`, LLDB trace types, and LLVM support streams. It depends on the base `Trace` API for binary data reads and live-state refresh contracts.

## Integration points
`TraceIntelPT` plugs into `PluginInterface`, LLDB command factories for process/thread trace start, the trace cursor API, the bundle loader/saver, gdb-remote trace start/state packets, and per-thread or per-CPU binary data access.

## Risks
The class surface mixes live and postmortem behavior; callers must account for optional CPU data, optional TSC conversion, and mode-dependent decoder ownership. `GetUpdatedStorage` refreshes live state implicitly, so methods that appear read-only can invalidate caches.

## Test/build signals
Header changes are validated by building the Intel PT plugin, command objects, bundle loader/saver, and decoders. API tests should instantiate live and postmortem traces, exercise both `Start` families, create cursors, and verify `TraceMode`-dependent behavior.
