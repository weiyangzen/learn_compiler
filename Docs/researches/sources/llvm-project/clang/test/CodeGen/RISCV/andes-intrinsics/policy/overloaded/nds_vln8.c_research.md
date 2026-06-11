# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vln8.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vln8.c`
Purpose: overloaded signed 8-bit load test for `__riscv_nds_vln8_*`, lowering to `llvm.riscv.nds.vln*`. It mirrors the non-overloaded file’s LMUL and policy coverage but uses short overloaded APIs `__riscv_nds_vln8_tu/tum/tumu/mu`. Important symbols are the overload names, LMUL-to-mask-type pairings, and masked policy immediates in the LLVM intrinsic calls. Integration role: verifies that the overloaded load interface preserves the same ABI/lowering behavior as the explicit type-suffixed interface. Risks/study notes: because all pointers are `const void *`, the tests mainly guard selection and policy encoding; data-layout or aliasing semantics are not exercised here.
