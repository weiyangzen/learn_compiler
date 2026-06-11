# Research: sources/llvm-project/clang/test/SemaCXX/uninit-asm-goto.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/uninit-asm-goto.cpp`
- Purpose: verifies uninitialized-variable analysis around `asm goto`, including outputs that initialize variables across indirect control-flow edges.
- Important symbols/config: tests 1–10 cover output constraints (`=r`, `+D`, early-clobber), fallthrough vs label edges, casts/dereferences, and one final real warning case.
- Dependencies/integration: combines GCC-style inline asm CFG modeling with `-Wuninitialized`.
- Risks/study notes: `asm goto` is tricky because it both mutates variables and alters control flow. Regressions typically come from CFG edge modeling or missed output-initialization semantics.
