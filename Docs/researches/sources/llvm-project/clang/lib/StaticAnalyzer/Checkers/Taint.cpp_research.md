# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/Taint.cpp

Source group: `group-004998-b6f4d288c8c0`
Grouped report: `Docs/researches/groups/group-004998-b6f4d288c8c0_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/Taint.cpp`
- Purpose: core taint-state implementation for the analyzer, covering full-symbol and partial-subregion taint.
- Important symbols/configuration: `TaintMap`, `DerivedSymTaint`, `TaintedSubRegions`, `addTaint/removeTaint`, `addPartialTaint`, `isTainted`, `getTaintedSymbolsImpl`.
- Dependencies: `ProgramStateTrait`, `StoreManager`, `LazyCompoundVal`, symbol hierarchy classes (`SymbolCast`, `SymbolDerived`, `SymbolRegionValue`), and analyzer options via `MaxTaintedSymbolComplexity`.
- Integration role: low-level library used by taint-producing and taint-consuming checkers; propagates taint through symbols, regions, derived symbols, casts, indices, and some lazy compound bindings.
- Risks: partial-taint region matching is incomplete for overlapping layouts such as unions; complexity cutoff can suppress taint queries on large symbolic expressions. Taint is tag-based and equality on tag kind matters.
- Study notes: the recursive `getTaintedSymbolsImpl` overload set is the key logic. `addTaint(SVal)` has a special path for lazy compound values to mass-taint structured returns.
