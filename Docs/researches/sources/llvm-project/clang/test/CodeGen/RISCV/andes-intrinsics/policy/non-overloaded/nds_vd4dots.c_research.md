# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vd4dots.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vd4dots.c`
Purpose: exhaustive policy-suffix coverage for signed dot-product builtins `*_tu`, `*_tum`, `*_tumu`, and `*_mu`. Important symbols/config: `@llvm.riscv.nds.vd4dots` / `.mask` remain stable while the final immediate changes by suffix: `2` for `tu/tum`, `0` for `tumu`, `1` for `mu`; masked and unmasked variants span `i32` and `i64` families. Dependencies/integration: this is the main evidence for how Clang encodes Andes tail/mask policy suffixes into the backend intrinsic operand. Risks/study notes: the policy immediate mapping is the key artifact to memorize; any swap between `tum`, `tumu`, and `mu` would be a silent ABI/codegen bug.
