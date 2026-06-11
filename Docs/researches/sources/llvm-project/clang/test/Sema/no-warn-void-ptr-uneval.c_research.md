# Research: sources/llvm-project/clang/test/Sema/no-warn-void-ptr-uneval.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/no-warn-void-ptr-uneval.c`
- Purpose: ensures dereferencing `void *` inside unevaluated contexts like `sizeof` and `typeof` does not diagnose.
- Key symbols: `sizeof(*vp)`, `sizeof(*(vp))`, `void inner(typeof(*vp));`
- Integration/risk/study: tests semantic suppression in unevaluated contexts, including GNU89.
