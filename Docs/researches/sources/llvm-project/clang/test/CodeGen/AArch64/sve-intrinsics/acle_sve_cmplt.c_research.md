# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmplt.c

Source group: `group-005125-a1aaf3bf596d`
Grouped report: `Docs/researches/groups/group-005125-a1aaf3bf596d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmplt.c`
- Purpose: CodeGen coverage for `svcmplt*` less-than operations, checking that Clang either reverses operands into strict-greater-than intrinsics or selects dedicated wide less-than intrinsics.
- Important symbols/configuration: The file reuses the shared harness (`MODE_ATTR`, `SVE_ACLE_FUNC`, C/C++ and overloaded-form `RUN:` lines), but the interesting checked detail is that non-wide IR expects `op2 > op1` rather than a distinct generic `cmplt` opcode.
- Dependencies: Depends on `<arm_sve.h>` and the LLVM intrinsic families `cmpgt*`, `cmphi*`, and `fcmpgt*` for standard/scalar cases, plus `cmplt.wide` and `cmplo.wide` for signed and unsigned wide comparisons; `convert.from/to.svbool` appears for 16/32/64-bit lane predicates.
- Integration role: This file documents Clang’s lowering strategy for strict-less-than ACLE builtins and ensures wide operations do not accidentally reuse the operand-reversal scheme when a dedicated backend intrinsic exists.
- Risks and study notes: Unsigned ordinary/scalar paths use reversed `cmphi`, while unsigned wide paths use `cmplo.wide`; that split is easy to mis-implement. This file is a good reference for which comparison families are aliases in the frontend and which have first-class backend support.
