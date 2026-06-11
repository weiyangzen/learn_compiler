# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrnt.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrnt.c`
Purpose: tests `svqshrnt_n_*`, the top-half merge form of narrowing saturating right shifts without rounding. It validates lowering to `llvm.aarch64.sve.{sqshrnt,uqshrnt}`.

Important symbols/configuration: same macro and `RUN` matrix as the rest of the directory. Each function seeds the result with a narrow vector and shifts/narrows a wider vector using immediate values `1` or width-max equivalents.

Dependencies/integration role: depends on `<arm_sve.h>` and on correct emission of the merge/destination operand into the LLVM intrinsic. It is the non-rounded counterpart to `qrshrnt`.

Risks/study notes: this file is mostly about preserving operand ordering and the correct intrinsic suffix. If studying the family, compare it with `qshrnb`: `_t` files always carry the destination narrow vector explicitly.
