# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vlnu8.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/non-overloaded/nds_vlnu8.c`
Purpose: same test shape as `nds_vln8.c`, but for unsigned 8-bit Andes loads via `__riscv_nds_vlnu8_v_u8*_*`. It uses the same target feature gate `+xandesvsintload` and verifies lowering to `llvm.riscv.nds.vlnu[.mask]`. Important symbols are the unsigned destination vector types `vuint8*`, LMUL-specific mask partners, and the same trailing masked-policy constants `2/0/1`. Integration role: distinguishes unsigned API spellings and LLVM intrinsic names from the signed load family while keeping the same policy ABI. Risks/study notes: because LLVM IR element type is still `i8`, signedness differences exist at the C intrinsic/API layer and intrinsic opcode name, so regressions here are likely naming or overload-table issues rather than IR type mismatches.
