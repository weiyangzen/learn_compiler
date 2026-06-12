# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/TraceIntelPTMultiCpuDecoder.cpp

## Purpose
This file implements system-wide/per-CPU Intel PT decoding by correlating CPU trace PSB blocks with perf context-switch intervals, then decoding instructions for individual threads across all CPU buffers.

## Important APIs/data structures
Key methods are the constructor, `TracesThread`, `FindLowestTSC`, `Decode`, `DoCorrelateContextSwitchesAndIntelPtTraces`, `CorrelateContextSwitchesAndIntelPtTraces`, `GetNumContinuousExecutionsForThread`, `GetTotalContinuousExecutionsCount`, `GePSBBlocksCountForThread`, `GetUnattributedPSBBlocksCount`, and `GetTotalPSBBlocksCount`. Core data includes `m_tids`, `m_continuous_executions_per_thread`, `m_decoded_threads`, `m_setup_error`, and PSB block counters.

## Control flow
Construction snapshots all thread IDs from traced processes. `Decode` first ensures correlation has run, then reads all CPU Intel PT buffers and decodes only PSB blocks attributed to the requested thread. Correlation loops over traced CPUs, splits each CPU trace into TSC-bearing PSB blocks, decodes context-switch executions, assigns PSB blocks whose TSCs fall inside each execution interval, tracks unmatched blocks, and sorts each thread's executions. Setup errors are memoized to avoid repeated expensive failures.

## Dependencies
The implementation depends on `TraceIntelPT`, `LibiptDecoder` helpers such as `SplitTraceIntoPSBBlock`, `FindLowestTSCInTrace`, and `DecodeSystemWideTraceForThread`, `PerfContextSwitchDecoder`, `DecodedThread`, LLDB binary CPU data callbacks, and Linux perf TSC conversion data.

## Integration points
`TraceIntelPT` creates this decoder for user-mode per-CPU postmortem/live traces and delegates thread decode, traced-thread checks, timing, and multi-CPU statistics to it. Trace info output reads its correlation counters.

## Risks
Correlation assumes context-switch executions and PSB blocks are time-ordered and carry TSCs. Missing TSC conversion is fatal. `m_total_psb_blocks` and `m_unattributed_psb_blocks` are incremented during correlation and rely on correlation running once. `GetTrace()` locks a weak pointer without explicit null checks.

## Test/build signals
Tests should feed synthetic CPU traces and context-switch traces to verify attribution, sorting, unmatched PSB counts, cached decode behavior, and missing-conversion errors. Build requires libipt decoder and perf context-switch decoder linkage.
