# Research: sources/llvm-project/clang/test/Parser/function-decls.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/function-decls.c`
- Purpose: AST-print smoke test for complex function declarators.
- Key details: `foo` computes `sizeof` of nested function-pointer and parameterized function-pointer types, including a function returning a pointer to function. No diagnostics are verified; the main contract is that parsing and pretty-printing succeed.
- Integration/risk/study notes: useful for declarator-shape coverage more than diagnostics.
