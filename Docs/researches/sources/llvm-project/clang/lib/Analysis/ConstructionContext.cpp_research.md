# Research: sources/llvm-project/clang/lib/Analysis/ConstructionContext.cpp

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/ConstructionContext.cpp`
- Purpose: builds normalized `ConstructionContext` objects from CFG-emitted “layers” describing how C++ objects are constructed, materialized, elided, returned, captured, or initialized.
- Important symbols: `ConstructionContextLayer::create()` allocates layers in `BumpVectorContext`; `isStrictlyMoreSpecificThan()` compares layer chains; `ConstructionContext::createFromLayers()`, `createBoundTemporaryFromLayers()`, and `createMaterializedTemporaryFromLayers()` validate layer shapes and instantiate specific subclasses such as `SimpleTemporaryObjectConstructionContext`, `ElidedTemporaryObjectConstructionContext`, `ArgumentConstructionContext`, and C++17 elision contexts.
- Dependencies and integration: depends on AST nodes like `MaterializeTemporaryExpr`, `CXXBindTemporaryExpr`, `DeclStmt`, `ReturnStmt`, `LambdaExpr`, `CXXCtorInitializer`, Objective-C message expressions, and the CFG’s layer production contract.
- Behavioral details: handles pre-C++17 elidable constructors via `ElidableConstructorKind`; treats lifetime-extended temporaries specially by dropping temporary destructor tracking; many impossible combinations are guarded with `llvm_unreachable`.
- Risks: correctness depends tightly on CFG layer sequencing invariants; failed construction-context creation can degrade modeling, especially around elision; many branches assume non-trivial destructors or exact AST forms.
- Study notes: this file is best read as a decoder from CFG metadata to semantic construction categories; understanding the `ConstructionContextItem::Kind` switch cases is the key.
