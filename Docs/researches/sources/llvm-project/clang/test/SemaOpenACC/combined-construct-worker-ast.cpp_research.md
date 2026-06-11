# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-worker-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-worker-ast.cpp`
Purpose: AST coverage for `worker` clauses on combined loops. Important symbols/config: bare `worker`, `worker(Val)`, `worker(num:Val)`, template `TemplateUses<T,One>`, and instantiation checks for dependent parameter and NTTP operands. Dependencies/integration: validates optional numeric operand handling and AST printing across `parallel`, `serial`, and `kernels` combined loops. Risks/study notes: simple but useful companion to the larger `worker` semantic policy file.
