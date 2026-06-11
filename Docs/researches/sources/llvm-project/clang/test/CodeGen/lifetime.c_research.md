# Research: sources/llvm-project/clang/test/CodeGen/lifetime.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/lifetime.c`
Purpose: validates ordinary optimization-driven lifetime marker insertion, including through an always-inline helper. `helper_no_markers` allocates `char a`; `lifetime_test` calls it and checks markers appear around the inlined lifetime. Dependencies are Clang driver `-O0..-O3` and LLVM lifetime intrinsics. Integration role: ensures frontend lifetime emission composes with inlining. Risk: markers should not appear at `-O0`, and helper-local scopes must survive inlining correctly.
