# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/SValBuilder.cpp

Source group: `group-005005-f0fa97b71396`
Grouped report: `Docs/researches/groups/group-005005-f0fa97b71396_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/SValBuilder.cpp`
- Purpose: provides the base implementation for constructing and transforming symbolic values (`SVal`, `Loc`, `NonLoc`) used throughout path-sensitive analysis.
- Important symbols/configuration: constructor initializes `BasicValueFactory`, `SymbolManager`, `MemRegionManager`, analyzer options, and canonical array-index type info. Core creators include `makeZeroVal`, `getRegionValueSymbolVal`, `conjureSymbolVal`, `getConjuredHeapSymbolVal`, `getDerivedRegionValueSymbolVal`, and region/pointer helpers like `getFunctionPointer`, `getBlockPointer`, and `getCXXThis`. `getConstantVal` has many AST fast-paths before falling back to AST constant evaluation.
- Dependencies/integration: central dependency for store, constraint, and expression evaluation layers. It uses AST types/expressions, `MemRegion`, `SymbolManager`, `ProgramStateManager`, and `CallEvent`. `RegionStore.cpp` and `SimpleSValBuilder.cpp` both rely on it heavily.
- Risks: many unsupported cases intentionally degrade to `UnknownVal`, especially floats, lazy compound arithmetic, complex pointer reinterpretation, and many casts. `evalIntegralCast` only adds special truncation handling for symbolic integers. Cast behavior depends heavily on `OriginalTy`; null original type is explicitly called out as uncertain.
- Study notes: read in three chunks: value/symbol creation, constant extraction, then cast machinery. `EvalCastVisitor` is the main semantic hub for type conversions and explains many downstream analyzer behaviors.
