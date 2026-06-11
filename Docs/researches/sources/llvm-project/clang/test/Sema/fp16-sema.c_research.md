# Research: sources/llvm-project/clang/test/Sema/fp16-sema.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/fp16-sema.c`
Purpose: verifies that plain `__fp16` cannot appear as a function parameter or return type, but pointers to `__fp16` can. Important symbols/config: direct declarations, function pointers, typedefs, and K&R-style definitions; integration role is enforcing target/language restrictions on half-precision scalar ABI usage; risk/study note: the repeated “did you forget * ?” diagnostic is the key user-facing recovery path.
