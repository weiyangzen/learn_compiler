# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copy-ast.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copy-ast.cpp`
Purpose: AST dump test for `copy`, deprecated alias `pcopy`, and deprecated alias `present_or_copy` on `parallel loop`, including modifier lists and array sections. `NormalUses` covers globals and pointer indexing; `TemplUses<NTTP,T,U>` checks dependent references and instantiated `SubstNonTypeTemplateParmExpr`. Integration role: locks AST representation of data-movement clauses plus modifier ordering. Risk/study note: because aliases keep distinct clause spellings in checks, refactoring canonicalization may affect this file.
