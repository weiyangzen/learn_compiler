# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPT.cpp

## Purpose
This file implements the `intel-pt` LLDB trace plugin: registration, live and postmortem trace construction, decoder dispatch, trace statistics dumping, CPU metadata discovery, live-state refresh, and translation of user start options into remote trace-start JSON.

## Important APIs/data structures
Key APIs are `TraceIntelPT::Initialize`, `CreateInstanceForTraceBundle`, `CreateInstanceForLiveProcess`, `CreateInstanceForPostmortemTrace`, `Decode`, `CreateNewCursor`, `DumpTraceInfo`, `GetRawTraceSize`, `DoRefreshLiveProcessState`, `IsTraced`, and the `Start` overloads. `PluginProperties` exposes decoding guard thresholds generated from `TraceIntelPTProperties.td`. The main mutable state is `m_storage`, which holds thread decoders, an optional multi-CPU decoder, TSC conversion data, task timers, and cached beginning-of-time state.

## Control flow
Plugin initialization registers the plugin with `PluginManager` using the bundle loader schema and live-process factory. Loading a postmortem trace builds either per-thread `ThreadDecoder` instances or a `TraceIntelPTMultiCpuDecoder` depending on whether CPU traces and kernel mode are present. Decoding first refreshes live process state, then dispatches to the multi-CPU decoder when present or to the per-thread decoder map otherwise. Cursor creation decodes the thread, computes a global beginning timestamp if possible, and wraps the decoded data in `TraceCursorIntelPT`. Trace start paths populate `TraceIntelPTStartRequest` with defaults plus configuration dictionary overrides and delegate to `Trace::Start`.

## Dependencies
The file depends on LLDB plugin management, target/process/thread trace infrastructure, `ThreadPostMortemTrace`, `ThreadDecoder`, `TraceCursorIntelPT`, `TraceIntelPTBundleLoader`, `TraceIntelPTBundleSaver`, JSON packet structs from `TraceIntelPTGDBRemotePackets`, and libipt `pt_cpu`. It also uses generated property definitions and parsing utilities for user-friendly size expressions.

## Integration points
It is the central integration point between LLDB's generic `Trace` interface and Intel PT-specific command objects, bundle persistence, raw binary data kinds, live gdb-remote trace state, and cursor-based trace navigation. Targets created from postmortem bundles receive the shared trace instance, while live processes store the trace on their target.

## Risks
Live-state refresh resets `m_storage`, so decoder caches are stop-state scoped. Missing TSC conversion disables time normalization and is fatal for per-CPU traces. `/proc/cpuinfo` parsing is string-based and can fail if expected fields differ. Multi-CPU raw-size reporting is not implemented. The default process buffer comment says 500MB while the constant is 5 MiB, so documentation and runtime expectations can diverge.

## Test/build signals
Build coverage requires generated property includes, Intel PT packet structs, libipt headers, and command object linkage. Runtime tests should cover live process start, thread start with size strings, postmortem per-thread bundles, per-CPU bundles with TSC conversion, JSON and text `thread trace dump info`, and failure paths for untraced threads or malformed CPU info.
