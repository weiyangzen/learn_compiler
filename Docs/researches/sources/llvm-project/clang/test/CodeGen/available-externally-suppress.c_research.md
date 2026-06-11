# Research: sources/llvm-project/clang/test/CodeGen/available-externally-suppress.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/available-externally-suppress.c`
Purpose: checks when inline functions are emitted versus suppressed, especially at `-O0`, `-O2 -fno-inline`, and under `-flto`. Key symbols are `f0`, `f1`, `test`, and `test1`, with LTO expected to preserve `available_externally` for inlining decisions. Integration is emission policy under optimization/LTO; study note is that `always_inline` can eliminate call sites even when the function body itself is not materially emitted.
