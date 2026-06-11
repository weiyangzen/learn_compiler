# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_logb.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_logb.c`
- Purpose: tests floating `svlogb` ACLE builtins for `f16/f32/f64` with `_z`, `_m`, and `_x` predication styles.
- Important symbols/config: same overloaded-form macro; `RUN` lines cover C and C++ under `+sve +sve2`.
- Dependencies and lowering: each function narrows `svbool_t` and calls `llvm.aarch64.sve.flogb.*`; `_z` passes `zeroinitializer` as the inactive vector, `_m` passes the explicit `inactive` operand, and `_x` passes `undef`.
- Integration role: checks that Clang encodes predication policy correctly when lowering ACLE `svlogb` wrappers to the single IR intrinsic family.
- Risks/study notes: this file is mainly about inactive-lane semantics; the output type is integer (`svint16_t/svint32_t/svint64_t`) even though the input is floating-point.
