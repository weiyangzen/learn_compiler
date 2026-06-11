# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/SymbolManager.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/SymbolManager.h`
- Defines the static analyzer’s symbolic value model: region-backed/data symbols (`SymbolRegionValue`, `SymbolConjured`, `SymbolDerived`, `SymbolExtent`, `SymbolMetadata`) plus expression nodes (`SymbolCast`, `UnarySymExpr`, `BinarySymExprImpl` with `SymIntExpr`/`IntSymExpr`/`SymSymExpr`).
- Core mechanics are LLVM interning and structural identity: every class exposes `Profile`, `SymExprAllocator` assigns stable `SymbolID`s, and `SymbolManager::acquire` uniquifies nodes in a `FoldingSet`; `SymbolManager` also tracks checker-added symbol liveness dependencies.
- Integration/risk notes: `SymbolReaper` is the dead-symbol sweep interface used by store/environment infrastructure and checker metadata; many constructors assert `isValidTypeForSymbol`, but `SymbolCast` explicitly tolerates `void` targets for taint handling. The `ImutContainerInfo<SymbolRef>` specialization is important for deterministic ordering across ASLR.
