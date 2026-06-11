# Research: sources/llvm-project/clang/test/CodeGen/memccpy-libcall.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memccpy-libcall.c`
Purpose: same pattern as `memalign-libcall.c` for `memccpy`. Key symbols/config: `-fno-builtin-memccpy`, direct call from `test13`, and the `nobuiltin` attribute; integration role is libcall preservation coverage for another libc builtin candidate; risk/study note is fragile only to builtin-recognition policy.
