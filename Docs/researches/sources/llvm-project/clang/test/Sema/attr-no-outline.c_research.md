# Research: sources/llvm-project/clang/test/Sema/attr-no-outline.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-no-outline.c`
Purpose: subject/arity test for `[[clang::no_outline]]` in C. The file checks rejection on a variable, acceptance on a function declaration, and rejection of spurious arguments; integration role is narrow but ABI-relevant because outlining suppression affects codegen decisions.
