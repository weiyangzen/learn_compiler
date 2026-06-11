# Research: sources/llvm-project/clang/test/Sema/offsetof-64.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/offsetof-64.c`
- Purpose: regression for huge-array handling in `__builtin_offsetof` on 64-bit targets.
- Key symbols: `Size = (1l << 58)`, `Chunk1`, `Chunk2`, `test1`, `test2`.
- Integration/risk/study: guards constant folding and large-type handling from crashes/overflow; `Chunk2` intentionally becomes invalid, and `offsetof` then ceases to be a constant expression.
