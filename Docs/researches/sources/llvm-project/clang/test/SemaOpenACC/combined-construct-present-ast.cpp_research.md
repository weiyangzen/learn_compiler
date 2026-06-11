# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-present-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-present-ast.cpp`
Purpose: AST regression for `present` on combined loops. Important symbols/config: globals plus `PointerParam[Global]`, template `TemplUses<NTTP,T>`, `seq present(...)` ordering, and instantiated NTTP substitution. Dependencies/integration: checks `present` clause operand ASTs for arrays, subscripts, plain vars, and NTTP references, plus coexistence with loop clauses. Risks/study notes: a concise AST counterpart to the larger semantic `present` tests; good for clause ordering in dumps.
