# Research: sources/llvm-project/clang/test/CodeGen/aligned_alloc-libcall.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/aligned_alloc-libcall.c`
Purpose: verifies `-fno-builtin-aligned_alloc` attaches the corresponding `nobuiltin` function attribute at the call site. Important symbols/config: declaration `aligned_alloc`, function `test`, and expected call attribute set containing `"no-builtin-aligned_alloc"`; integration is frontend suppression of builtin knowledge for a specific library call. Risks/study notes: this matters when the compiler would otherwise infer stronger semantics or fold special alignment behavior.
