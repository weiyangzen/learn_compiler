# Research: sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-data-member-cmp.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-data-member-cmp.cpp`
Purpose: checks equality/inequality comparison of data-member pointers across CIR abstract form and lowered integer-offset form. Important symbols are `eq`/`ne`, `cir.cmp` on `!cir.data_member` before lowering, and plain `i64` comparisons after lowering. Integration role: this is a focused ABI-lowering test ensuring that comparison semantics survive representation lowering on both x86_64 and AArch64. Risks/study notes: because the representation is just an offset/sentinel here, regressions would usually come from type lowering rather than comparison logic itself.
