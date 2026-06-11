# Research: sources/llvm-project/clang/test/CodeGen/linkage-redecl.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/linkage-redecl.c`
Purpose: regression for linkage after redeclaration. `test2_i` is `static` but referenced via inner `extern int test2_i;`, and `f` is first declared `static` then defined as `extern`, yet must retain internal linkage per C99 6.2.2p3. Dependencies are ordinary C linkage rules and IR linkage emission. Integration role: protects redeclaration-merging semantics that are ABI visible. Risk: mistaken externalization would change symbol visibility.
