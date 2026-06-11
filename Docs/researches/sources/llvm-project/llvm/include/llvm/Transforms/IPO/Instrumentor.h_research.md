# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/Instrumentor.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/Instrumentor.h`
- Purpose: very large, configurable instrumentation framework that can instrument modules, globals, functions, basic blocks, and specific instructions via generated runtime calls.
- Important symbols: `IRTArg`, `IRTCallDescription`, `InstrumentationLocation`, `BaseConfigurationOption`, `InstrumentationConfig`, `InstrumentationOpportunity`, concrete opportunities like `FunctionIO`, `AllocaIO`, `ModuleIO`, `GlobalVarIO`, `StoreIO`, `LoadIO`, and the top-level `InstrumentorPass`.
- Dependencies/integration: combines IR-building, config-driven runtime signature synthesis, caching, JSON config/stub support, filtering, value replacement, and runtime-prefix/string handling; uses `InstrumentorUtils` helpers heavily.
- Risks/study notes: this is effectively a mini framework, not a single pass. Key things to study first are location kinds, `IRTArg` flags (`REPLACABLE`, `POTENTIALLY_INDIRECT`, etc.), and how `InstrumentationOpportunity::instrument` gates work via callbacks and string filters. Because values can be replaced, this can be semantics-changing, not purely observational.
