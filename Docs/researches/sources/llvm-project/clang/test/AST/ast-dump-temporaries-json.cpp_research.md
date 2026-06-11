# Research: sources/llvm-project/clang/test/AST/ast-dump-temporaries-json.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-temporaries-json.cpp`
Purpose: validates JSON AST structure for temporary lifetime and cleanup nodes. Key coverage is `ExprWithCleanups`, `MaterializeTemporaryExpr`, `CXXBindTemporaryExpr`, extending temporary lifetime through references, and full-expression temporaries from implicit conversions in `BindTemp` and `MaterializeTemp`. Study note: this file is especially useful for understanding the layering of casts and temporaries in Clang’s expression tree; risk is high sensitivity to cleanup-placement and constructor/destructor modeling.
