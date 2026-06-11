# Research: sources/llvm-project/clang/test/CodeGen/attr-mustprogress.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-mustprogress.c`
Purpose: verifies when Clang attaches `llvm.loop.mustprogress` metadata to loops based on language standard and `-ffinite-loops` / `-fno-finite-loops`. Key symbols are the loop families `f*`, `w*`, `d*`, `F/W/D`, plus metadata nodes `[[LOOP1]]`..`[[LOOP6]]`. Integration role is semantic lowering of forward-progress rules into loop metadata; risk is high because it depends on subtle standard-mode policy and exact branch shapes.
