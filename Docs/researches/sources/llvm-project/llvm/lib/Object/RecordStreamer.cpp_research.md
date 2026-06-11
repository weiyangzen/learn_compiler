# Research: sources/llvm-project/llvm/lib/Object/RecordStreamer.cpp

Source group: `group-006369-c404fb053aeb`
Grouped report: `Docs/researches/groups/group-006369-c404fb053aeb_research.md`

## `sources/llvm-project/llvm/lib/Object/RecordStreamer.cpp`
- Purpose: `MCStreamer` implementation that records symbol definition/use/global/weak state while assembly is parsed, then materializes `.symver` aliases with matching bindings.
- Important symbols: state transitions in `markDefined`, `markGlobal`, `markUsed`; overrides of `emitLabel`, `emitAssignment`, `emitSymbolAttribute`; `SymverAliasMap`; `flushSymverDirectives`.
- Dependencies/integration: sits between MC layer and IR `Module`; uses `Mangler` plus IR `GlobalValue` lookup to recover linkage when assembly alone is insufficient.
- Risks: binding recovery is heuristic across asm and IR views; `.symver` handling has a TODO around raw `"@@@"` semantics; many streamer callbacks only record metadata and do not emit format-specific output.
