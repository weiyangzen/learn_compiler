# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-no_create-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-no_create-ast.cpp`
Purpose: AST dump test for `no_create` on combined constructs. Important symbols/config: `Global`, `GlobalArray`, `NormalUses(float*)`, templated `TemplUses<NTTP,T,U>`, and `present` used alongside `no_create` to check clause sequencing in the AST. Dependencies/integration: validates AST representation of plain variables, array subscripts, NTTP references, and mixed data clauses after template substitution/PCH. Risks/study notes: useful reference for how data clauses with heterogeneous operands print in the AST.
