# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_symbolize.cpp

## Purpose
This file wraps sanitizer common symbolization for TSan reports and guards symbolizer execution from recursive interceptor handling.

## Important APIs/data structures
APIs include `EnterSymbolizer`, `ExitSymbolizer`, `SymbolizeCode`, `SymbolizeData`, `SymbolizeFlush`, and weak external symbolizer hooks `__tsan_symbolize_external` and `__tsan_symbolize_external_ex`. `SymbolizedStackBuilder` accumulates frames from external symbolizers.

## Control flow
`EnterSymbolizer` marks the current thread as in-symbolizer and increments interceptor ignore depth; `ExitSymbolizer` reverses it. `SymbolizeCode` detects external PCs via `kExternalPCBit`, first tries the multi-frame external hook, falls back to the legacy single-frame hook, and otherwise calls sanitizer `Symbolizer::SymbolizePC`. `SymbolizeData` asks the common symbolizer for global data info and wraps it in a report location.

## Dependencies
It depends on sanitizer common symbolization, placement new, TSan flags/report/runtime state, and external weak hook conventions.

## Integration points
`tsan_rtl_report.cpp` uses this file to symbolize stack IDs, memory operation stacks, mutex stacks, thread creation stacks, and globals. External runtimes such as JITs can provide symbolization for non-native PCs.

## Risks
Symbolization calls may invoke intercepted library functions; the in-symbolizer guard is required to avoid recursion and deadlocks. Static legacy buffers are single-thread oriented and assume serialized reporting. External hook behavior must preserve allocated string lifetimes through report printing.

## Test/build signals
Race report tests that assert function/file output indirectly exercise this path. External PC symbolization requires dedicated frontend/JIT tests. Build signals include weak symbol support.
