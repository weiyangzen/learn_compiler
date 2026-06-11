# Research: sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_i8mm___sme_AND_i8mm.c

Source group: `group-006034-acb512fc7d16`
Grouped report: `Docs/researches/groups/group-006034-acb512fc7d16_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sve_feature_dependent_sve_AND_i8mm___sme_AND_i8mm.c`
Purpose: positive Sema test for `i8mm`-gated integer matrix multiply dot-product builtins under both standard SVE and SME streaming usage. The file expects no diagnostics.

Important symbols/configuration: `test`, `test_streaming`, and `test_streaming_compatible` all call the signed/unsigned mixed dot-product families `svsudot*` and `svusdot*`, covering vector-vector, vector-scalar `_n_`, lane, and explicitly suffixed `_s32` spellings.

Dependencies/integration role: requires `<arm_sve.h>`, `+i8mm`, and the AArch64 test target. Integration-wise this is a focused feature gate test for a small but ABI-relevant intrinsic family.

Risks/study notes: the surface is small, so any failure usually points directly to incorrect i8mm feature metadata or overload declarations. The signed/unsigned operand ordering is the main detail worth checking when studying or extending the generator.
