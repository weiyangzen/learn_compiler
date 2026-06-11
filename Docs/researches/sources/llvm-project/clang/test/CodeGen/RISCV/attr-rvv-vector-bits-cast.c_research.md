# Research: sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-cast.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/attr-rvv-vector-bits-cast.c`
- Purpose: tests explicit conversions among fixed RVV types, sizeless RVV types, and GNU fixed-size vectors declared with `vector_size`.
- Important symbols/config: repeated fixed aliases for `int32m1`, `float64m1`, `bool1/4/32`; `gnu_int32m1_t` is `int32_t __attribute__((vector_size(__riscv_v_fixed_vlen / 8)))`; conversion helpers `to_*` and `from_*`.
- Dependencies/integration: uses direct return-value compatibility for fixed<->sizeless paths and `llvm.vector.insert/extract` for GNU fixed vector interop; checks char-based TBAA metadata on memory traffic.
- Observed behavior: RVV fixed/sizeless conversions are ABI no-ops in LLVM IR; GNU vector interop is memory-based for returns/arguments, with `<8 x i32>` fixed vectors inserted into or extracted from scalable `<vscale x 2 x i32>` under the chosen VLEN.
- Risks/study notes: GNU vectors are not treated as RVV-native even when bit width matches, so conversions can introduce loads/stores and `sret` returns. The duplicate `fixed_float64m1_t` typedef is harmless test redundancy but worth noticing when scanning.
