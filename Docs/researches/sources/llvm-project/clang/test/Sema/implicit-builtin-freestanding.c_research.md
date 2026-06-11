# Research: sources/llvm-project/clang/test/Sema/implicit-builtin-freestanding.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/implicit-builtin-freestanding.c`
Purpose: confirms no builtin-library diagnostics under `-ffreestanding`, `-fno-builtin`, or per-function builtin disable. Important symbols/config: plain user-defined `malloc(int)` and `expected-no-diagnostics`; integration role is negative coverage for builtin injection; risk/study note: tiny but important policy guardrail.
