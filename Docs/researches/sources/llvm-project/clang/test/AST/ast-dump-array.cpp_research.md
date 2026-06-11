# Research: sources/llvm-project/clang/test/AST/ast-dump-array.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-array.cpp`
Purpose: covers array-specific AST nodes beyond APValue dumping: lambda capture array initialization, dependent-sized arrays, and dependent array subscripting rules. Important symbols are `testArrayInitExpr`, class template `array`, and `testDependentSubscript`; checks target `ArrayInitLoopExpr`, `ArrayInitIndexExpr`, `DependentSizedArrayType`, and type computation for many `ArraySubscriptExpr` cases. Integration is semantic analysis of dependent arrays; study note: this file is useful for understanding when Clang intentionally preserves `<dependent type>` even with known element types.
