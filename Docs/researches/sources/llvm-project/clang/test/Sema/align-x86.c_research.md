# Research: sources/llvm-project/clang/test/Sema/align-x86.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/align-x86.c`
Current i386 Darwin alignment semantics test. It distinguishes preferred alignment (`__alignof__` 8) from ABI alignment (`_Alignof` 4) for scalar and complex types, checks packed struct behavior, and exercises the subtle difference between `aligned` placed before vs after a struct definition on array element size. This file is a key study note for Clang’s dual-alignment model.
