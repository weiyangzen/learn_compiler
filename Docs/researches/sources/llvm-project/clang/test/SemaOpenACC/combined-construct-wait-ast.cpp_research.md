# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-wait-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-wait-ast.cpp`
Purpose: AST/FileCheck coverage for all `wait` clause spellings on combined loops. Important symbols/config: bare `wait`, queue list, `queues:` tag, `devnum:` prefix, multiple `wait` clauses, template `TemplUses(U)`, dependent `U::value`, and instantiated `HasInt` conversion behavior. Dependencies/integration: validates AST encoding of optional devnum expression, queue-tag bit, and expression list contents across normal and templated forms. Risks/study notes: one of the best references for `wait` syntax lowering into AST fields.
