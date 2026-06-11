# Research: sources/llvm-project/clang/test/CIR/CodeGen/union-agg-init.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/union-agg-init.cpp`
Purpose: companion to the C file, validating union aggregate initialization in C++ mode and highlighting different zero-initialization behavior.

Important symbols/configuration: `vec3`, `Trivial`, `ret_vec3`, `ret_trivial`. `ret_vec3` still stores explicit `x/y/z` values, but the file comment notes that C++ mode does not do the same zero-padding behavior as the C test. `ret_trivial` checks `{}` initialization of a trivial union member via store of zero to `a`.

Dependencies/integration: same CIR/LLVM/C++ CodeGen comparison style as the C file, but focused on C++ initialization semantics rather than padding via `memcpy` constants.

Risks/study notes: the contrast with `union-agg-init.c` is the main study value. Keep this pair together when reasoning about language-mode-dependent aggregate initialization.
