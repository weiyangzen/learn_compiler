# Research: sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/OffsetOfExpr.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RecursiveASTVisitorTests/OffsetOfExpr.cpp`
Purpose: detailed coverage for `OffsetOfExpr` component traversal. Key symbols: `OffsetOfNodeRecorder`, `Component`, `TraverseOffsetOfNode`, `VisitOffsetOfNode`, `VisitOffsetOfExpr`, and `VisitOnly` for default-dispatch verification. Deps: `TestVisitor.h`, `clang/AST/Expr.h`, `runToolOnCodeWithArgs` for `-fno-delayed-template-parsing`. Role: documents field/array/identifier component kinds, array-expression slot numbering, pointer stability against `OffsetOfExpr::getComponent`, and dependent-template behavior. Risks/study notes: this is one of the richer AST-shape tests in the set; comments explain subtle invariants worth preserving.
