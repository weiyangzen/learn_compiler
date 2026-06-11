# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-inline-asm-fixed-length-vector.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-inline-asm-fixed-length-vector.c`
- Purpose: validates inline asm constraints on fixed-length vectors when RVV is enabled with fixed `vscale=2`.
- Important symbols/config: typedefs using `riscv_rvv_vector_bits(__riscv_v_fixed_vlen)` plus ordinary `ext_vector_type`; constraints tested are `vr`, `vd`, and `vm`.
- Dependencies: `<riscv_vector.h>`, `<stdbool.h>`, `+v`, `-mvscale-min/max=2`; checks expect fixed LLVM vector types like `<4 x i32>` and `<16 x i1>`.
- Integration role: ensures Clang bridges fixed-length source vector types onto RVV register classes/constraints, including boolean mask lowering.
- Risks: depends on exact fixed-vlen expansion from the chosen `vscale`; changing RVV fixed-length lowering would affect all checks.
- Study notes: demonstrates that ordinary ext vectors can still use RVV asm constraints once representable in the fixed-length ABI model.
