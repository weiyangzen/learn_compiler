# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshl.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qshl.c`
Purpose: large coverage file for `svqshl` saturating shift-left builtins across signed/unsigned types, predicate modes (`_z`, `_m`, `_x`), and scalar `_n_` forms. It checks lowering to `llvm.aarch64.sve.{sqshl,uqshl}` and `.u` variants, mirroring the structure of `qrshl` but without rounding.

Important symbols/configuration: `SVE_ACLE_FUNC`, `SVE_OVERLOADED_FORMS`, `CPP-CHECK`, and `-fclang-abi-compat=latest` are central setup knobs. `_z` paths visibly zero inactive lanes with `select`; non-byte element widths require `convert.from.svbool`; `_n_*` tests splat scalar shifts into vectors before calling the vector intrinsic.

Dependencies/integration role: depends on `<arm_sve.h>`, AArch64 SVE2 target enablement, and LLVM intrinsic selection. This is a high-volume front-end regression suite intended to pin down predication semantics, signed/unsigned family choice, and scalar-to-vector immediate lowering patterns.

Risks/study notes: because the file is mechanically repetitive, the important parts are the few structural differences: `_z` vs `_m` vs `_x`, signed vs unsigned intrinsic family, and vector-splat lowering for scalar shift counts. `_x` again maps to distinct `.u` intrinsic names rather than the zeroing sequence used by `_z`.
