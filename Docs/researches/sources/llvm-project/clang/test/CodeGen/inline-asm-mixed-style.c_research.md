# Research: sources/llvm-project/clang/test/CodeGen/inline-asm-mixed-style.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline-asm-mixed-style.c`
Purpose: validates mixed MS-style `__asm` blocks and GNU-style `__asm__` statements in the same TU under `-fasm-blocks`. `f` alternates block asm, volatile asm, and asm goto while checking final assembly spelling. Dependency surface is x86 backend, freestanding mode, and MS asm block support. Integration role: ensures parser/lowering coexistence for legacy MS syntax plus GNU syntax. Risk: asm-goto and volatility variants often have separate parser paths, so mixed-style regressions are plausible.
