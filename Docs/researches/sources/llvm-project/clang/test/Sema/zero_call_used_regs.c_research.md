# Research: sources/llvm-project/clang/test/Sema/zero_call_used_regs.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/zero_call_used_regs.c`
Parser/semantic test for `zero_call_used_regs` attribute arguments. The macro `_zero_call_used_regs(...)` drives failure cases for arity/type and success cases for all supported strings such as `"skip"`, `"used-gpr"`, and `"all"`; risk is purely attribute option table drift.
