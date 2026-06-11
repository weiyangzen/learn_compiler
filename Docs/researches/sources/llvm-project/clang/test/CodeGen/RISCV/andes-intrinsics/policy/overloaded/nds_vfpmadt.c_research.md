# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vfpmadt.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vfpmadt.c`
Purpose: overloaded version of the `vfpmadt` test matrix, ensuring `__riscv_nds_vfpmadt_*` lowers to `llvm.riscv.nds.vfpmadt*` across LMULs, mask policies, and rounding forms. The configuration and structure match `nds_vfpmadb.c`, but the intrinsic opcode is `vfpmadt`. Important symbols are overloaded `tu/tum/tumu/mu` APIs, explicit `__RISCV_FRM_RNE` overloads, and the visible immediate encodings in `FileCheck`. Integration role: protects parity between overloaded and non-overloaded Andes packed-fp APIs for the `vfpmadt` operation specifically. Risks/study notes: this file is almost a mechanical twin of the non-overloaded version, so any mismatch between the two likely indicates frontend header/builtin table issues rather than backend lowering logic.
