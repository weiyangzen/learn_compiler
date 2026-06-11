# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmple.c

Source group: `group-005125-a1aaf3bf596d`
Grouped report: `Docs/researches/groups/group-005125-a1aaf3bf596d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmple.c`
- Purpose: Tests `svcmple*` less-than-or-equal lowering, with emphasis on the fact that many non-wide forms are implemented by operand reversal onto existing `>=` intrinsics rather than distinct backend opcodes.
- Important symbols/configuration: Same test harness macros and `RUN:` matrix as the other files; the checked IR makes operand order part of the contract, since `svcmple(op1, op2)` is expected to lower as compare-`op2 >= op1`.
- Dependencies: Relies on `<arm_sve.h>` plus LLVM intrinsics `cmpge*`, `cmphs*`, and `fcmpge*` for ordinary and scalar forms, while wide forms use dedicated `cmple.wide` / `cmpls.wide` intrinsics; narrower element sizes again require `svbool` conversion shims.
- Integration role: This file guards a frontend canonicalization path: Clang can satisfy `<=` by swapping operands into an existing `>=` builtin family, except for wide operations where dedicated backend intrinsics are selected.
- Risks and study notes: Operand-swapping is the core risk here, especially for `_n_` scalar forms where the splat must appear on the left side of the compare in IR; unsigned wide uses `cmpls.wide`, which is easy to confuse with `cmphs` used by the non-wide unsigned paths.
