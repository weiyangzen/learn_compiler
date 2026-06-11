# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vlnu8.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/overloaded/nds_vlnu8.c`
Purpose: masked overloaded test for unsigned special loads `__riscv_nds_vlnu8(mask, base, vl)`. Important symbols/config: same `+xandesvsintload` configuration, but CHECKs use `@llvm.riscv.nds.vlnu.mask.*` and return unsigned vectors. Dependencies/integration: verifies signed/unsigned overload partitioning in the load family when a mask is present. Risks/study notes: as with the signed variant, coverage shown here is masked-only; the interesting failure mode is dispatching to `vln` instead of `vlnu`.
