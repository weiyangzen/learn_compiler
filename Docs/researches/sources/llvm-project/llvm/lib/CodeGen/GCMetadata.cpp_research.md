# Research: sources/llvm-project/llvm/lib/CodeGen/GCMetadata.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GCMetadata.cpp`
- Purpose: provides GC strategy/module/function metadata analyses and the legacy `GCModuleInfo` immutable pass.
- Important symbols/config: `CollectorMetadataAnalysis` builds a `GCStrategyMap` keyed by GC name; `GCFunctionAnalysis` produces `GCFunctionInfo`; `GCModuleInfo` caches `GCFunctionInfo` and strategy instances across legacy passes.
- Dependencies: `Function::hasGC()/getGC()`, module/function analysis manager proxies, and `getGCStrategy(Name)` factory.
- Integration role: foundational analysis layer used by GC lowering and machine GC analysis.
- Risks: invalidation is name-based: if a function references a GC strategy not already in the map, the module result invalidates; legacy and new-PM paths maintain parallel caching mechanisms.
- Study notes: separate the concerns: strategy discovery at module scope, per-function info objects, and the older immutable-pass cache.
