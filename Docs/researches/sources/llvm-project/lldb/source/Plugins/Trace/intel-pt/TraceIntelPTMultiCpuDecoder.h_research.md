# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTMultiCpuDecoder.h

## Purpose
This header declares the Intel PT multi-CPU decoder used when a trace has one Intel PT buffer per CPU and context-switch data is needed to reconstruct per-thread execution.

## Important APIs/data structures
Public APIs include `Decode`, `TracesThread`, per-thread and global continuous-execution/PSB counters, and `FindLowestTSC`. Private APIs include `CorrelateContextSwitchesAndIntelPtTraces`, `DoCorrelateContextSwitchesAndIntelPtTraces`, and `GetTrace`. State includes a weak trace pointer, traced TID set, optional map from TID to `IntelPTThreadContinousExecution` lists, decoded-thread cache, setup-error string, and PSB counters.

## Control flow
The class is expected to be recreated after each live stop. Decoding is lazy: the first request correlates context switches and Intel PT subtraces, then per-thread decode results are cached. Statistic queries read the correlation cache when present and otherwise report zero.

## Dependencies
The header depends on libipt decoder types, perf context-switch decoder types, thread decoder declarations, `TraceIntelPTSP`, LLDB TID types, LLVM `Expected`/`DenseMap`, and C++ optional/set containers.

## Integration points
`TraceIntelPT` owns this decoder in storage for per-CPU user-mode traces and uses it for cursor creation, traced-thread checks, timing summaries, and beginning-of-time discovery.

## Risks
The weak pointer requires the owning `TraceIntelPT` to outlive decode operations. Consumers must tolerate zero stats before correlation. The misspelled `Continous` type and `GePSBBlocksCountForThread` API names are externally visible within the plugin and should be handled carefully during refactors.

## Test/build signals
Build checks require all decoder helper headers. Tests should instantiate a multi-CPU decoder from a trace with known threads, verify `TracesThread`, force decode, and inspect correlation counters.
