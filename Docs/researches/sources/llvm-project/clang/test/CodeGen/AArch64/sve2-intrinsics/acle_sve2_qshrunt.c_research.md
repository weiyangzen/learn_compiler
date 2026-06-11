# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrunt.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshrunt.c`
Purpose: verifies `svqshrunt_n_*`, the signed-input to unsigned-output top-half merge narrowing saturating right-shift intrinsics without rounding. It lowers to `llvm.aarch64.sve.sqshrunt.*`.

Important symbols/configuration: same `SVE_ACLE_FUNC` macro, overloaded-form switch, and C/C++ `RUN` coverage. Functions take an unsigned narrow destination vector plus a signed wide source vector and use immediates `1`, `8`, `16`, or `32` depending on width.

Dependencies/integration role: depends on `<arm_sve.h>` and correct mapping of mixed-signedness merge-style narrowing to the right LLVM intrinsic. This completes the matrix with the non-rounded, unsigned-destination, top-half case.

Risks/study notes: this is another operand-order-sensitive file. Together with `qshrunb`, it documents the split between bottom-result creation and top-half merge forms, which is easy to miss if only reading ACLE names.
