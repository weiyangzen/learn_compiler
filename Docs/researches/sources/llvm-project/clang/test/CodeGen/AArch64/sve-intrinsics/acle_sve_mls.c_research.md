# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_mls.c

Source group: `group-005135-3075e18045ea`
Grouped report: `Docs/researches/groups/group-005135-3075e18045ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_mls.c`
- Purpose: companion codegen test for SVE multiply-subtract intrinsics `svmls*`, mirroring the `svmla` coverage matrix across integer/FP, predication modes, scalar `_n_` forms, and FP lane forms.
- Important symbols/configuration: same harness pattern as `acle_sve_mla.c`: `-fclang-abi-compat=latest`, `MODE_ATTR` for SME streaming mode, and `SVE_ACLE_FUNC` for overloaded/non-overloaded ACLE names. Checks explicitly distinguish `mls/fmls` from `mla/fmla`.
- Dependencies: `<arm_sve.h>`, LLVM intrinsics `llvm.aarch64.sve.mls`, `fmls`, `.u` variants for `_x`, `convert.from.svbool`, scalar splat IR, and `fmls.lane` for lane-indexed FP operations.
- Integration role: ensures Clang preserves subtract semantics while still applying the same masking, scalar broadcast, and lane-immediate lowering rules as the accumulate tests. It also checks target acceptance for both SVE and SME compilation modes.
- Risks and study notes: because the file is structurally parallel to `svmla`, accidental opcode substitution is a realistic maintenance risk. When studying it, compare the IR mnemonics and predication behavior rather than the repetitive wrapper functions; the valuable signal is where subtraction-specific intrinsics appear and where `_x` still uses `.u` forms.
