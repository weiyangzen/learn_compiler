# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-inline-asm-rvv.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-inline-asm-rvv.c`
- Purpose: checks scalable RVV inline asm constraints and explicit vector-register clobbers.
- Important symbols/config: `test_v_reg` clobbers `v1` and `x1`; `test_vr`, `test_vd`, `test_vm` use constraints `vr`, `vd`, `vm` on RVV vector/mask types.
- Dependencies: `<riscv_vector.h>`, `+v`.
- Integration role: validates that scalable vector types map to the correct LLVM asm constraint classes (`^vr`, `^vd`, `^vm`) and that named vector registers are accepted as clobbers.
- Risks: exact scalable lane counts (`nxv2i32`, `nxv64i1`) reflect current RVV type mapping and may shift with ABI changes.
- Study notes: `vd` is stricter than `vr`; this file is a clean reference for constraint spelling.
