# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTBundleSaver.h

## Purpose
This header declares the Intel PT bundle saver facade used to persist a trace session to disk for later `trace load`.

## Important APIs/data structures
The only public API is `TraceIntelPTBundleSaver::SaveToDisk(TraceIntelPT &, FileSpec, bool)`, returning the created `trace.json` `FileSpec` or an error. The `compact` flag controls per-CPU trace/context-switch filtering.

## Control flow
Callers pass a trace object and destination directory; the implementation creates directories, writes binary data and modules, builds JSON bundle metadata, and returns the description path.

## Dependencies
The header depends on `TraceIntelPT`, Intel PT JSON structs, LLDB `FileSpec`, and LLVM `Expected`.

## Integration points
`TraceIntelPT::SaveToDisk` delegates to this class. Its output schema and path choices must stay compatible with `TraceIntelPTBundleLoader`.

## Risks
The compact option is meaningful only for per-CPU traces, so callers must not assume it affects per-thread data. The saver is intentionally thin here; behavioral guarantees live in the implementation.

## Test/build signals
Build signals are successful inclusion from the trace plugin and saver implementation. Runtime tests should assert that `SaveToDisk` returns the bundle description path and that the saved bundle reloads.
