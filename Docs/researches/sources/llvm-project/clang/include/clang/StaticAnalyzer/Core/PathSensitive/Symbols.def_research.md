# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/Symbols.def

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/Symbols.def`
- X-macro inventory for `SymExpr` kinds; it centralizes concrete symbols, abstract symbols, and contiguous kind ranges.
- Important groupings are `BINARYSYMEXPRS` (`IntSymExprKind`..`SymSymExprKind`) and `SYMBOLS` (`SymbolConjuredKind`..`SymbolRegionValueKind`), which support `classof(Kind)` range checks in headers like `SymbolManager.h`.
- Study note: changes here are ABI/API-shaping for enum layout and must stay synchronized with any code that depends on contiguous kind ranges.
