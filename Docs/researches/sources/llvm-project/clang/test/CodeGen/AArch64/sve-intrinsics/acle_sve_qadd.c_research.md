# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qadd.c

Source group: `group-005138-ddccb2729533`
Grouped report: `Docs/researches/groups/group-005138-ddccb2729533_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_qadd.c`
- Purpose: tests saturating add intrinsics for signed (`sqadd`) and unsigned (`uqadd`) vector forms plus scalar-splat `_n_*` variants.
- Important symbols/config: `SVE_ACLE_FUNC` covers overloaded and non-overloaded spellings; scalar forms broadcast the scalar operand before the intrinsic call.
- Dependencies/integration: direct vector forms lower to `llvm.aarch64.sve.{s,u}qadd.x.nxv*`; `_n_*` tests use `insertelement`/`shufflevector` splats rather than separate scalar intrinsics.
- Risks/study notes: signed vs unsigned behavior is distinguished entirely by intrinsic family selection; this is a good file for seeing how ACLE scalar-vector mixed ops are normalized into vector-vector IR.
