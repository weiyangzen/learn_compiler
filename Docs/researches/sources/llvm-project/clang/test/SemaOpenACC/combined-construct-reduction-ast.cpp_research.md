# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-reduction-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-reduction-ast.cpp`
Purpose: AST regression for `reduction` clauses on combined loops. Important symbols/config: `NormalFunc`, template `TemplFunc`, dependent static member `T::SomeFloat`, dependent typedef `typename T::IntTy`, and instantiated `InstTy`. Dependencies/integration: tests operator spelling capture (`+`, `*`, `max`) and variable-reference ASTs across dependent and instantiated forms. Risks/study notes: focused on AST shape only, not reduction legality; use with the semantic reduction file to connect AST nodes to rule enforcement.
