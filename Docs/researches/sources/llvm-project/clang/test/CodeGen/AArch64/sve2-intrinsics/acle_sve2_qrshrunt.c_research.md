# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrunt.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshrunt.c`
Purpose: verifies `svqrshrunt_n_*`, the signed-input to unsigned-output narrowing rounded saturating right-shift top intrinsics. It checks the merge/destination form lowering to `llvm.aarch64.sve.sqrshrunt.*`.

Important symbols/configuration: same `SVE_ACLE_FUNC`, overloaded-form switch, and C/C++ coverage. Each function takes a preexisting unsigned narrow vector plus a signed wide vector, then uses immediate shifts `1` or the maximum narrowing shift.

Dependencies/integration role: depends on `<arm_sve.h>` and correct lowering of mixed signedness plus top-half merge semantics. Compared with `_runb`, this file guards the two-source merge calling convention.

Risks/study notes: operand ordering is again the fragile part, especially because signedness differs between operands and result. The test is useful as a template for spotting whether a future refactor accidentally swaps `_runb` and `_runt` lowering.
