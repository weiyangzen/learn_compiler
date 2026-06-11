# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_mla.c

Source group: `group-005135-3075e18045ea`
Grouped report: `Docs/researches/groups/group-005135-3075e18045ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_mla.c`
- Purpose: exhaustive codegen coverage for SVE multiply-accumulate intrinsics `svmla*`, including integer and FP vector forms, predication modes (`_z`, `_m`, `_x`), scalar `_n_` forms, and FP lane forms.
- Important symbols/configuration: `-fclang-abi-compat=latest` is enforced in all `RUN` lines; `MODE_ATTR` adds SME streaming compatibility; `SVE_ACLE_FUNC` supports overloaded/non-overloaded headers. The checks distinguish zeroing (`select ... zeroinitializer`), merging, and “don’t care/undef-style” `_x` lowering via `.u` intrinsics.
- Dependencies: `<arm_sve.h>`, LLVM intrinsics `llvm.aarch64.sve.mla`, `fmla`, `*.u` variants for `_x`, `convert.from.svbool` for narrowed predicates, and `fmla.lane` for immediate-lane FP forms. Scalar `_n_` tests depend on IR splat formation via `insertelement` + `shufflevector`.
- Integration role: this is a front-end-to-LLVM contract test for ACLE semantics across type families and predication policies, and it also verifies C++ mangled names and overloaded builtin resolution.
- Risks and study notes: the largest regression surface is semantic drift between `_z`, `_m`, and `_x`; scalar forms also rely on correct scalar-to-vector broadcast generation; lane forms validate immediate bounds by testing both lowest and highest legal lanes. The integer and FP families deliberately lower to different intrinsic namespaces (`mla` vs `fmla`), which is worth tracking when reading backend changes.
