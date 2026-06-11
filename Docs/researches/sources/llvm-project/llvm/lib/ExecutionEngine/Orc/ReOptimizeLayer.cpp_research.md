# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/ReOptimizeLayer.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/ReOptimizeLayer.cpp`
Purpose: adds runtime-triggered reoptimization for callable IR-only materialization units by cloning modules, profiling, generating versioned impl symbols, and redirecting exported entrypoints. Important symbols are `ReOptMaterializationUnitState`, `addOrcRTLiteSupport`, `registerRuntimeFunctions`, `emitMUImplSymbols`, `rt_reoptimize`, and the injected `__orc_rt_reoptimize`; configuration hinges on `ProfilerFunc`, `ReOptFunc`, `CallCountThreshold`, and `RSManager`. Dependencies include LLVM IRBuilder/Module APIs, ORC dispatch handlers, mangling, resource trackers, and redirectable symbols; integration role is sitting above an IR base layer and below call sites that can bounce to newer implementations. Risks/study notes: only callable symbols are supported, version/state races are guarded by per-MU mutexes, and symbol renaming plus redirects means stale-version checks and resource cleanup are central to correctness.
