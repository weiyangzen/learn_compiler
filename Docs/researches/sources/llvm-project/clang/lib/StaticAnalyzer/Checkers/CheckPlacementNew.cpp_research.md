# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckPlacementNew.cpp

Source group: `group-004990-3274520ac26e`
Grouped report: `Docs/researches/groups/group-004990-3274520ac26e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckPlacementNew.cpp`
- Purpose: diagnose misuse of the reserved global placement `new` when provided storage is too small or insufficiently aligned.
- Important symbols/config: `PlacementNewChecker` hooks `check::PreStmt<CXXNewExpr>`. It only analyzes default placement new (`isReservedGlobalPlacementOperator()`). Two bug types: insufficient storage (`SBT`) and bad alignment (`ABT`).
- Dependencies: symbolic extent APIs (`getDynamicExtentWithOffset`), AST type size/alignment queries, `MemRegion` subclasses (`VarRegion`, `FieldRegion`, `ElementRegion`), and bugreporter value tracking.
- Integration role: low-level memory-layout check useful for ABI-sensitive C++ code. It combines concrete size comparison with region-based alignment reasoning, including offsets into arrays/fields.
- Risks: capacity checks only fire when both target size and place size are concrete. Alignment logic is region-shape dependent and may skip symbolic offsets or non-region placement expressions. The checker reports but does not refine state after diagnosis.
- Study notes: `getExtentSizeOfNewTarget` handles array/object allocation size computation; alignment handling is split by region kind. The checker is intentionally narrow to built-in placement new, avoiding custom overload semantics.
