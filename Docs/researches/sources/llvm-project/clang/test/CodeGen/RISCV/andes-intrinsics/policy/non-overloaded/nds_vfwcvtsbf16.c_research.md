# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vfwcvtsbf16.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vfwcvtsbf16.c`
Purpose: verifies non-overloaded widening BF16-to-F32 conversion intrinsics lower to `llvm.riscv.nds.vfwcvt.s.bf16.*`. It runs only with `+v` and Andes BF16 convert support `+xandesvbfhcvt`, using `<andes_vector.h>` and checking five LMUL combinations from `bf16mf4 -> f32mf2` through `bf16m4 -> f32m8`. Important symbols are `__riscv_nds_vfwcvt_s_bf16_f32*_*` wrappers and the corresponding destination/source type pairings, which encode widening semantics directly in the C signature. Integration role: this protects type-lowering and intrinsic-selection for Andes BF16 support in Clang CodeGen. Risks/study notes: only `_tu` forms are covered here, so policy/mask interactions are intentionally out of scope; the main thing to study is the exact LMUL mapping and intrinsic suffix construction.
