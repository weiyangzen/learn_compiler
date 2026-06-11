# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_u_s.c

Source group: `group-005710-71b3dda7eabf`
Grouped report: `Docs/researches/groups/group-005710-71b3dda7eabf_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/overloaded/sf_mm_u_s.c`
- Purpose: Verifies unsigned-by-signed integer matrix-multiply lowering.
- Important symbols/config: `vuint8m8_t` × `vint8m8_t` must map to `llvm.riscv.sf.mm.u.s.i64.nxv64i8.nxv64i8`.
- Dependencies/integration: Same integer matrix-multiply feature path as neighboring files.
- Risks/study notes: Completes the signedness permutation set; failures here usually mean overload ambiguity or swapped operand interpretation.
