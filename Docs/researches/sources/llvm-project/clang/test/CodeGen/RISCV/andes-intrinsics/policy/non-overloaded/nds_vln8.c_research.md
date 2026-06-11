# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vln8.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vln8.c`
Purpose: checks non-overloaded signed 8-bit Andes vector-load intrinsics map to `llvm.riscv.nds.vln*` IR intrinsics. Configuration requires `riscv64`, `+zve64x`, and `+xandesvsintload`; the test spans all 8-bit LMULs from `mf8` to `m8` and policy suffixes `_tu/_tum/_tumu/_mu`. Important symbols are `__riscv_nds_vln8_v_i8*_*`, the mask types paired to each LMUL, and the observed policy encoding in masked calls (`2` for `tum`, `0` for `tumu`, `1` for `mu`). Dependencies are just `<andes_vector.h>` and the expected LLVM intrinsics `@llvm.riscv.nds.vln[.mask].nxv*i8.p0.i64`. Integration role: validates frontend ABI/type plumbing for pointer-based Andes signed narrow loads. Risks/study notes: since the base pointer is `const void *`, type safety is deferred entirely to intrinsic selection; this file is mainly about correct mask-width and policy lowering, not memory semantics.
