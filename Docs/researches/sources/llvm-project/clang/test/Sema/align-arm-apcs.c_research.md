# Research: sources/llvm-project/clang/test/Sema/align-arm-apcs.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/align-arm-apcs.c`
ABI alignment regression for `apcs-gnu` on ARM. A single `__alignof__` check ensures `struct s0 { double; int; }` aligns to 4, matching APCS rather than EABI expectations. This is a compact ABI-contract sentinel.
