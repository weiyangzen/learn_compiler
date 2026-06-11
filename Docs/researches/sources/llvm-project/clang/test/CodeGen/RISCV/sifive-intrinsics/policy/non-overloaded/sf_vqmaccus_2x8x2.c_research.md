# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccus_2x8x2.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccus_2x8x2.c`
Purpose: CodeGen coverage for non-overloaded SiFive `__riscv_sf_vqmaccus_2x8x2_i32m*_tu` wrappers on RV64 with `+v` and `+xsfvqmaccdod`. The key symbols are the four typed entrypoints and the expected `@llvm.riscv.sf.vqmaccus.2x8x2.*` intrinsics; the final `i64 2` in checks is the policy/immediacy being preserved. Dependency is entirely `sifive_vector.h` plus Clang/LLVM lowering; integration-wise this validates that unsigned `vs1`, signed `vs2`, LMUL scaling, and `_tu` policy survive into IR. Risk/study note: this only checks direct lowering shape, not semantic correctness of the arithmetic or masked variants.
