# Research: sources/llvm-project/clang/include/clang/Analysis/ConstructionContext.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/ConstructionContext.h`
- Purpose: models how C++ object construction appears in AST/CFG, so analyses can reason about where a constructor’s result goes.
- Important symbols/configuration: `ConstructionContextItem` tags local-variable/new/return/materialization/destructor/elision/argument/lambda-capture/initializer triggers; `ConstructionContextLayer` builds parent-linked partial context chains; `ConstructionContext` and many subclasses classify final cases such as simple variables, C++17 elided copies, temporaries, returned values, arguments, and lambda captures.
- Dependencies/integration/risks/study notes: depends heavily on C++ AST node taxonomy (`DeclStmt`, `CXXBindTemporaryExpr`, `MaterializeTemporaryExpr`, `CXXCtorInitializer`, `LambdaExpr`, etc.) plus `BumpVectorContext`; this header encodes language-version-sensitive distinctions, especially copy elision; study `createFromLayers()` and the `Kind` ranges first, because subclass `classof` logic and array-init loop handling drive downstream pattern matching.
