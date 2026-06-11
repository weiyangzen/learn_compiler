# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-vector-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-vector-ast.cpp`
Purpose: AST dump coverage for `vector` clauses on combined loops, with and without length arguments. Important symbols/config: `NormalUses`, template `TemplateUses<T,One>`, `vector`, `vector(Val)`, `vector(length:One)`, and instantiation checks for plain and NTTP-derived operands. Dependencies/integration: validates clause presence, optional operand ASTs, and substitution behavior on `parallel`, `serial`, and `kernels` combined loops. Risks/study notes: compact AST reference for distinction between bare `vector` and length-bearing variants.
