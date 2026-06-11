# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_dupq_const.c

Source group: `group-005128-5129a7f6cb7c`
Grouped report: `Docs/researches/groups/group-005128-5129a7f6cb7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_dupq_const.c`
- Purpose: assembly-level optimization test for constant `svdupq_n_b*` patterns.
- Important symbols/config: compiled directly to assembly at `-O1` for `aarch64-none-linux-gnu`; each function returns a constant predicate pattern and checks for a single `ptrue` plus `ret`.
- Dependencies: `arm_sve.h`; FileCheck against emitted AArch64 assembly rather than LLVM IR.
- Integration role: validates constant-folding/selection so all-true boolean tuple inputs collapse to the canonical predicate-generating instruction for the correct granularity (`.h`, `.s`, `.d`).
- Risks: narrow coverage: only all-true or alternating-true cases shown here, and only predicate-returning forms; sensitive to instruction selection spelling and optimization thresholds.
- Study notes: this file complements `acle_sve_dupq.c` by testing post-optimization code quality rather than raw builtin lowering.
