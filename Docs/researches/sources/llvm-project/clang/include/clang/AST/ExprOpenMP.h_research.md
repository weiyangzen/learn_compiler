# Research: sources/llvm-project/clang/include/clang/AST/ExprOpenMP.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/ExprOpenMP.h`
- Purpose: defines OpenMP-specific expression nodes for array shaping (`OMPArrayShapingExpr`) and OpenMP 5 iterators (`OMPIteratorExpr`).
- Important symbols: `OMPArrayShapingExpr` stores dimensions, base expression, and per-dimension bracket ranges in trailing storage; `OMPIteratorExpr` stores iterator decls, `begin:end[:step]` triplets, punctuation locations, and `OMPIteratorHelperData` for normalized counter/update machinery.
- Dependencies/configuration: depends only on `Expr` plus `ComputeDependence`; variable-sized storage again uses `TrailingObjects`, and the helper structs expose exactly what later lowering needs (`CounterVD`, `Upper`, `Update`, `CounterUpdate`).
- Integration role: these nodes are the semantic representation for OpenMP syntax that is richer than ordinary C/C++ expressions and must survive AST traversal/serialization before lowering to loop/control constructs.
- Risks: all indexing into iterator/range storage is offset-based and manually encoded through enum offsets; off-by-one or mismatched `NumIterators`/`NumDims` would misinterpret memory. `children()` exposes only expression ranges, not helper decls/metadata, so AST consumers must know helpers live outside normal child traversal.
- Study notes: `OMPIteratorHelperData` is the key to understanding how user-written iterator ranges become normalized iteration spaces for later transformation.
