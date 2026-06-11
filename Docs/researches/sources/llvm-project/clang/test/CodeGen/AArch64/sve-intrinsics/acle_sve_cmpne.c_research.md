# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpne.c

Source group: `group-005125-a1aaf3bf596d`
Grouped report: `Docs/researches/groups/group-005125-a1aaf3bf596d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpne.c`
- Purpose: Verifies lowering of SVE ACLE `svcmpne*` not-equal operations for integer and floating vectors, scalar-splat forms, and signed wide forms visible in this file.
- Important symbols/configuration: Same shared harness macros and `RUN:` coverage; unlike ordered comparisons, the checked IR largely uses one direct intrinsic family (`cmpne` / `fcmpne`) instead of signedness-specific opcode variants.
- Dependencies: Uses `<arm_sve.h>` and expects `llvm.aarch64.sve.cmpne*`, `fcmpne*`, `cmpne.wide*`, plus `convert.from/to.svbool` for narrower predicates and `insertelement`/`shufflevector` splats for `_n_` scalar arguments.
- Integration role: This test confirms that equality-style comparisons bypass the signed/unsigned opcode split seen in `cmpge/cmpgt/cmple/cmplt`, making it a useful control case for the ACLE builtin lowering pipeline.
- Risks and study notes: Because signed and unsigned ordinary forms share the same IR opcode, a frontend bug here is more likely to involve lane-width/predicate handling than intrinsic selection. In the visible excerpt, wide coverage is only present for signed forms, so this file is narrower than the ordered-comparison tests.
