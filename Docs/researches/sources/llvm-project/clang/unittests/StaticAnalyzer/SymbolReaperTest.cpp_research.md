# Research: sources/llvm-project/clang/unittests/StaticAnalyzer/SymbolReaperTest.cpp

Source group: `group-006128-9abc8b90403a`
Grouped report: `Docs/researches/groups/group-006128-9abc8b90403a_research.md`

## `sources/llvm-project/clang/unittests/StaticAnalyzer/SymbolReaperTest.cpp`
- Purpose: regression test for liveness propagation from a subregion to its super-region in `SymbolReaper`.
- Important symbols: `SuperRegionLivenessConsumer`, `SymbolReaper`, `markLive`, `isLiveRegion`.
- Dependencies/integration: uses `ExprEngineConsumer`, AST lookup helpers, and analyzer region classes (`VarRegion`, `FieldRegion`).
- Tested behavior: after creating regions for `s` and `s.x`, marking the field region live must also make the enclosing variable region live, even when `SymbolReaper` is constructed with null location context so the variable would otherwise look dead.
- Risks/study notes: very focused on region-liveness bookkeeping; it does not exercise symbolic liveness or full CFG-driven dead-symbol collection.
