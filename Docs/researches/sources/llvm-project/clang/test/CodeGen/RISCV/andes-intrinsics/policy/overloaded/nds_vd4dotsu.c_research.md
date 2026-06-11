# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vd4dotsu.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vd4dotsu.c`
Purpose: checks mixed-sign Andes dot-product lowering for signed first operand and unsigned second operand via overloaded `__riscv_nds_vd4dotsu_*`. The coverage matrix mirrors `nds_vd4dots.c`: 8-bit inputs accumulating to `i32`, 16-bit inputs accumulating to `i64`, and all four policy families. Important symbols are the mixed `vint*`/`vuint*` operand signatures and LLVM intrinsic name `vd4dotsu`, which is the key distinction from the fully signed form. Integration role: protects the signedness-specific overloaded dispatch table in `<andes_vector.h>` and Clang builtin lowering. Risks/study notes: IR vector element types are still integer vectors, so the regression surface is mainly choosing the right intrinsic opcode, not changing low-level LLVM types.
