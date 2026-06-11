# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-gcc-regs.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-gcc-regs.c`
- Purpose: positive test that numeric and alias GCC register names for GPRs, FPRs, and condition-code registers are accepted and canonicalized.
- Important symbols/integration: register variables using `$r0`/`zero`, `$a0`, `$fp`, `$f0`/`fa0`, `$fcc0`, etc., with `CHECK-COUNT-2` asserting alias pairs map to the same canonical register. Risk/study note: valuable for parser/name-table regressions; the canonicalized register choice in IR is the main contract.
