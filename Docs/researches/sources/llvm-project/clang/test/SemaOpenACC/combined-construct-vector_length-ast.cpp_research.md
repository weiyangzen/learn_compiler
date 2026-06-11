# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-vector_length-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-vector_length-ast.cpp`
Purpose: AST regression for `vector_length` on combined loops. Important symbols/config: `some_short`, `CorrectConvert`, template `TemplUses(T,U)`, dependent `U::value`, and instantiation via `HasInt`. Dependencies/integration: validates AST expression capture for direct calls, parameter refs, and dependent static members under `parallel`/`kernels` combined loops. Risks/study notes: simpler sibling of `num_workers`; useful when tracing AST differences between similar tuning clauses.
