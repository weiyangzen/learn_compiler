# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-self-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-self-ast.cpp`
Purpose: AST dump coverage for `self` on combined loops, both bare and expression-bearing, and its coexistence with `if`. Important symbols/config: template `TemplFunc`, `InstTy::SomeFloat`, bare `self`, `self(expr)`, `if(expr) self(expr)` ordering, and instantiation checks. Dependencies/integration: validates AST representation of optional self-condition expressions and clause ordering within `OpenACCCombinedConstruct`. Risks/study notes: especially useful because `self` may carry `NULL` or an expression, and both forms are checked here.
