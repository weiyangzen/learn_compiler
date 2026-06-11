# Research: sources/llvm-project/clang/test/Headers/no-xend.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/no-xend.cpp`
- Purpose: Inclusion regression for `<intrin.h>` after `<immintrin.h>` under a pushed `target("avx")` attribute.
- Notes: No code is emitted; this protects against xend/transactional-memory declaration conflicts introduced by per-function target attributes.
