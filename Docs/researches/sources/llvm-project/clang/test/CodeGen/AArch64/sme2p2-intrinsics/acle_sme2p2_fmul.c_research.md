# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2p2-intrinsics/acle_sme2p2_fmul.c

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2p2-intrinsics/acle_sme2p2_fmul.c`
Purpose: tests SME2.2/SVE grouped floating multiply intrinsics, including vector-group by vector-group and vector-group by single-vector forms.

Important symbols/configuration: `SVE_ACLE_FUNC` switches between overloaded and non-overloaded ACLE spellings based on `SVE_OVERLOADED_FORMS`. `RUN` lines cover C, C++, and overloaded-form builds with `+sme +sme2p2`. Functions are `__arm_streaming` and lower to `llvm.aarch64.sve.fmul.*` plus `fmul.single.*` for x2/x4 groups over `f16`, `f32`, `f64`.

Dependencies/integration role: depends on `arm_sme.h`, ACLE overloading rules, and LLVM SVE intrinsic selection for tuple-like vector-group values. It validates Clang’s handling of aggregate SVE arguments/results in SME2.2 arithmetic intrinsics.

Risks: only multiply is covered; bugs in other grouped arithmetic ops could survive. Overloaded/non-overloaded form coverage is good, but tests still focus on IR signatures and call routing rather than semantic correctness.

Study notes: distinguish `svmul_single_*` from `svmul_*`: the former takes an x2/x4 group plus one scalar-width SVE vector and lowers to `fmul.single.x{2,4}`, while the latter multiplies two equally grouped operands and lowers to `fmul.x{2,4}`.
