# Research: sources/llvm-project/clang/test/Sema/attr-print.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-print.c`
Purpose: generic AST-printer coverage for GNU attributes, `__declspec`, pointer-width/ownership qualifiers, availability spelling normalization, and asm labels. `FileCheck` asserts printed source form for declarations like `aligned`, `const`, `__ptr32/__ptr64`, and `availability(macos, ...)`; integration role is source regeneration/canonical spelling fidelity.
