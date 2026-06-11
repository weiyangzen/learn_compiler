# Research: sources/llvm-project/clang/test/CodeGen/inline2.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline2.c`
Purpose: smaller focused matrix for redeclaration ordering of `inline`, `extern inline`, and ordinary definitions across GNU89 vs C99. Functions `f0`-`f9`, `fA`, `fB`, and `test_all` exercise combinations that should become either normal definitions or `available_externally`. Dependency is Darwin/i386 CodeGen with no LLVM opts. Integration role: protects redeclaration-merging logic in the frontend. Risk: source-order-sensitive bugs are common here.
