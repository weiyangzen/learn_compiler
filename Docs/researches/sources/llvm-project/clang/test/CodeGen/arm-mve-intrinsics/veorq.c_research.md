# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/veorq.c

Source group: `group-005744-68c1c0dc6f6c`
Grouped report: `Docs/researches/groups/group-005744-68c1c0dc6f6c_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/veorq.c`
Purpose: tests vector bitwise XOR lowering for integer and floating-point MVE types, plus masked and `_x` predicated forms. Important symbols are `veorq_*`, `veorq_m_*`, `veorq_x_*`, with float variants lowering through `bitcast` to integer vectors before `xor` or predicated `llvm.arm.mve.eor.predicated.*`. Dependencies are `arm_mve.h`, `+mve.fp`, and predicate conversion via `llvm.arm.mve.pred.i2v.*`. Integration role: it confirms frontend typing rules for integer vs float vectors and checks that predicated operations use either an explicit inactive value or `undef`. Risk: there is a visible inconsistency at the end of the file, where `test_veorq_m_f32` is labeled as `_m_` but calls `veorq_x`/`veorq_x_f32` and checks `undef` inactive semantics, so the test name does not match the exercised API. Study note: the float cases are useful examples of how Clang models bitwise ops on FP vectors without dedicated FP intrinsics.
