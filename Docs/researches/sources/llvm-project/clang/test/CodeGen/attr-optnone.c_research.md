# Research: sources/llvm-project/clang/test/CodeGen/attr-optnone.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-optnone.c`
Purpose: verifies that `optnone` implies `noinline`, suppresses `optsize`/`minsize`, but still allows `always_inline` callees to inline into an `optnone` function. Key symbols are `test2`, `test3`, and `test4`, compiled under default, `-Os`, and `-Oz`. Integration role is precedence testing among optimization-related attributes; study note is the explicit no-call check proving `test2` was inlined into `test4`.
