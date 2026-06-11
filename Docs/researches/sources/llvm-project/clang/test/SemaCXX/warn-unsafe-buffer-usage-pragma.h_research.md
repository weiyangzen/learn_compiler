# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma.h

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma.h`
Small macro-driven include fragment that increments `p1` in suppressed contexts or `p2` where warnings are expected. It has no standalone semantics; its integration role is to let parent tests verify pragma state across `#include`.
