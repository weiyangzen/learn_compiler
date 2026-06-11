# Research: sources/llvm-project/clang/test/Sema/builtin_set_flt_rounds.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin_set_flt_rounds.c`
Purpose: target-gated test for `__builtin_set_flt_rounds`. On unsupported x86_64 it errors as unavailable; on MIPS the wrong-type struct argument is also checked. Integration role: distinguishes backend support from ordinary parameter typing.
