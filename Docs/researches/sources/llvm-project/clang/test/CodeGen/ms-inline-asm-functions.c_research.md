# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm-functions.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm-functions.c`
Purpose: backend-facing test that MS asm symbol references become the right direct or indirect machine instructions. `foo`, `bar`, `baz`, and naked `naked` cover direct calls/jumps, `dllimport`, local/global function pointers, and raw symbol moves. Integration role spans parser to final asm emission; risk is wrong relocation/call form.
