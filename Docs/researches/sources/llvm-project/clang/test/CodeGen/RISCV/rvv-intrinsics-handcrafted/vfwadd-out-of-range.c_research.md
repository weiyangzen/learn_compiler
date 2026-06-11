# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwadd-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfwadd-out-of-range.c`
Purpose: negative RM validation for widening floating add operations. Important symbols/config: tests `vfwadd` in `{vv,vf,wv,wf}` forms over `vfloat16mf2_t` inputs and `vfloat32m1_t` results, with masked and all tail-policy variants; enabled by `+zfh +zvfh`. Dependencies/integration: exercises wider type relationships encoded in `<riscv_vector.h>` while still focusing on RM immediate semantics. Risks/study notes: good cross-product coverage of widening and accumulator forms, but still only one invalid RM and one type width pairing.
