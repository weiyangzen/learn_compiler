# Research: sources/llvm-project/clang/test/CodeGen/memalign-libcall.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/memalign-libcall.c`
Purpose: ensures `-fno-builtin-memalign` preserves a library call and attaches the correct function attrs. Key symbols/config: declaration of `memalign`, `test`, and attribute set `{ nobuiltin "no-builtin-memalign" }`; integration role is builtin suppression coverage; study note is the check is on call emission and call-site attrs, not semantics of allocation.
