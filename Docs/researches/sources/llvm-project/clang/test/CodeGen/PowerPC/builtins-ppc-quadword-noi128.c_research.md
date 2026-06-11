# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-quadword-noi128.c

Source group: `group-005172-3829a2166721`
Grouped report: `Docs/researches/groups/group-005172-3829a2166721_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-quadword-noi128.c`
- Purpose: validates `u128` convenience APIs on targets/configurations where the source interface uses `vector unsigned char` rather than explicit vector `__int128` types.
- Configuration: optimized LE and AIX runs with Power8 vector + ISA 2.07.
- Important symbols: wrappers for `vec_subc_u128`, `vec_subec_u128`, `vec_sube_u128`, `vec_add_u128`, `vec_addc_u128`, `vec_adde_u128`, and composed arithmetic in `test_sub`.
- Dependencies: `<altivec.h>` macros or overloads that map to `@llvm.ppc.altivec.vsubcuq`, `vsubecuq`, `vsubeuqm`, `vaddcuq`, `vaddecuq`, `vaddeuqm`, or plain `<1 x i128>` `add/sub`.
- Integration role: ensures the header-level fallback API remains usable even without directly exposing vector `__int128` in source expressions.
- Risks: these tests depend on exact canonicalization into `<1 x i128>` and are sensitive to header implementation changes between builtin form and synthesized `add/sub`.
- Study notes: `test_sub` and `test_add` show that some “u128” APIs lower to generic IR arithmetic, while carry/borrow variants require PPC-specific intrinsics.
