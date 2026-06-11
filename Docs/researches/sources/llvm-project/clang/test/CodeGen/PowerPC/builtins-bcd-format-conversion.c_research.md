# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-bcd-format-conversion.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-bcd-format-conversion.c`
Purpose: verifies pwr9 BCD format-conversion builtins lower to the right LLVM intrinsics with the correct immediates; important symbols include `__builtin_ppc_bcdcopysign`, `bcdsetsign`, `bcdshift`, `bcdshiftround`, `bcdtruncate`, and unsigned variants; integration role is binding frontend builtins to `llvm.ppc.bcd*` intrinsics and preserving immediate arguments; risk/study note: only positive forms are covered, not diagnostic paths for invalid immediates.
