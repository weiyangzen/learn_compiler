# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vfpmadb.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vfpmadb.c`
Purpose: broad policy and RM matrix for floating packed-half builtin `__riscv_nds_vfpmadb_vf_*`, including `tu`, `tum`, `tumu`, `mu`, and the corresponding RM forms. Important symbols/config: CHECKs cover `@llvm.riscv.nds.vfpmadb` / `.mask`, passthrough comes from explicit `maskedoff`, RM uses `7` by default and `0` for `__RISCV_FRM_RNE`, and policy immediates are `2` (`tu/tum`), `0` (`tumu`), and `1` (`mu`). Dependencies/integration: this file ties together scalar-vector builtin lowering, policy encoding, explicit passthrough handling, and RM operand encoding under `+xandesvpackfph`. Risks/study notes: this is one of the denser ABI-relevant tests in the set; study the operand order carefully because `maskedoff`, `op1`, scalar `op2`, optional mask, RM, and policy are all encoded positionally.
