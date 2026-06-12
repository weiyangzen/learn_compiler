# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerTracePC.cpp

## Purpose

`FuzzerTracePC.cpp` implements libFuzzer's SanitizerCoverage callbacks, coverage table management, value profiling, focus-function tracking, stack-depth feature collection, and weak hooks for comparison/string functions.

## Important APIs and Data Structures

- Global `TracePC TPC` and exported TLS `__sancov_lowest_stack`.
- Initialization methods: `HandleInline8bitCountersInit()` and `HandlePCsInit()`.
- Coverage methods: `UpdateObservedPCs()`, `PCTableEntryIdx()`, `PCTableEntryByIdx()`, `SetFocusFunction()`, `ObservedFocusFunction()`, and `PrintCoverage()`.
- Value profile methods: `HandleCallerCallee()`, `HandleCmp()`, and `AddValueForMemcmp()`.
- Exported callbacks: `__sanitizer_cov_8bit_counters_init`, `__sanitizer_cov_pcs_init`, `trace_cmp*`, `trace_switch`, `trace_div*`, `trace_gep`, and weak comparison/string hooks.

## Control Flow

Coverage initialization records counter ranges and PC tables. Each input execution resets maps and counters, target instrumentation increments counters or calls value hooks, then `CollectFeatures()` and `UpdateObservedPCs()` convert nonzero counters/value bits/stack depth into feature IDs and observed PCs. Deprecated `trace-pc-guard` callbacks print a migration warning and exit.

## Dependencies

The file depends on fuzzer builtins, corpus definitions, dictionaries, external sanitizer functions, I/O, platform attributes, utility helpers, and `FuzzerValueBitMap`.

## Integration Points

`FuzzerLoop.cpp` uses `TPC` for feature collection, observed PCs, focus-function checks, coverage printing, and reset logic. `FuzzerMutate.cpp` consumes recent compare and memmem tables populated here. Merge mode serializes observed PC indexes through this API.

## Risks

Counter-table and PC-table sizes must match for precise PC mapping. Callback functions run in instrumented hot paths and are marked no-sanitize for correctness and performance. Weak string hooks must avoid reading unbounded target memory, so they cap lengths and ignore uninteresting equal or tiny comparisons.

## Test and Build Signals

Signals include module/PC table load messages, new PC/function reports when enabled, nonzero feature collection for instrumented targets, value-profile-driven dictionary mutations, and coverage reports filtered to interesting source files.
