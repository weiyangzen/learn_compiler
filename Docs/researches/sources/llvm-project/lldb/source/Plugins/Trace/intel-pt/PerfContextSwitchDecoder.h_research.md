# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/PerfContextSwitchDecoder.h

## Purpose
Declares data structures and functions for interpreting perf context-switch traces used by Intel PT per-CPU tracing. It exposes normalized continuous execution intervals in TSC space.

## Important APIs/data structures
- `ThreadContinuousExecution`: CPU, tid, pid, variant, and TSC union for execution intervals.
- Variants: `Complete`, `HintedStart`, `HintedEnd`, `OnlyStart`, and `OnlyEnd`.
- Accessors: `GetLowestKnownTSC`, `GetStartTSC`, and `GetEndTSC`.
- Named constructors for each variant.
- `DecodePerfContextSwitchTrace` and `FilterProcessesFromContextSwitchTrace`.

## Control flow
Raw perf records are decoded into interval objects, and callers reason about complete or partial interval bounds through the accessor methods rather than directly reading the union. Filtering is a separate operation that produces a reduced binary trace buffer.

## Dependencies
Includes Intel PT GDB remote packet timing conversion types, LLDB scalar types, LLVM error support, and standard set/vector containers.

## Integration points
`LibiptDecoder.h` embeds `ThreadContinuousExecution` in `IntelPTThreadContinousExecution`, and `LibiptDecoder.cpp` uses its bounds to choose and truncate PSB block decoding for a thread.

## Risks
The union is valid only according to `variant`; misuse can read the wrong member. `OnlyStart` and `OnlyEnd` use open-ended defaults through accessors, so downstream code must treat them as uncertain intervals rather than precise ranges.

## Test/build signals
Build checks the API against decoder implementation and Intel PT consumers. Unit tests should validate each named constructor, accessor semantics, decode output for partial traces, and process filtering.
