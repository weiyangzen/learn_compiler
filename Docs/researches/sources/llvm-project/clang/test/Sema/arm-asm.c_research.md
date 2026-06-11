# Research: sources/llvm-project/clang/test/Sema/arm-asm.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-asm.c`
ARM inline-asm constraint validation. It checks an invalid output constraint (`=&b`), acceptance of 64-bit `"r"` operands, and conflicts between fixed register variables and clobber lists. Integration is with ARM backend constraint parsing surfaced through Sema.
