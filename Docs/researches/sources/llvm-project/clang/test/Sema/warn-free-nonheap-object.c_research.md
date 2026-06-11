# Research: sources/llvm-project/clang/test/Sema/warn-free-nonheap-object.c

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-free-nonheap-object.c`
- Purpose: verifies `-Wfree-nonheap-object` in C for obvious frees of globals, statics, locals, arrays, and struct subobjects.
- Important symbols/config: minimal declarations of `malloc`, `free`, `size_t`; `struct S { int I; char *P; };`; `test()` contains scoped scenarios with positive and negative expectations.
- Dependencies/integration: pure Sema test under `%clang_cc1 -fsyntax-only -verify`; no CFG analysis is expected.
- Risks/study notes: comments explicitly record a known gap: freeing through an alias pointer (`int *P = &I; free(P);`) is not diagnosed because it would require control-flow/dataflow reasoning.
