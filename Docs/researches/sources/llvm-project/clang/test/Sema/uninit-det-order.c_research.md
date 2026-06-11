# Research: sources/llvm-project/clang/test/Sema/uninit-det-order.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/uninit-det-order.c`
- Purpose: checks deterministic ordering of `-Wuninitialized` warnings and notes.
- Important symbols/configuration: `pr14901` uses uninitialized `b` then `c`; `FileCheck` asserts output order and source locations.
- Dependencies/integration: pipes diagnostics to `FileCheck` instead of `-verify`.
- Risks/study notes: not about whether warnings exist, but about stable emission order.
