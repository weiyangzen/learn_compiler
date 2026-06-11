# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vldr.c

Source group: `group-005744-68c1c0dc6f6c`
Grouped report: `Docs/researches/groups/group-005744-68c1c0dc6f6c_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vldr.c`
Purpose: tests gather-load-with-writeback intrinsics where the base address vector is both consumed and updated. Important symbols are `vldrwq_gather_base_wb_*`, `vldrdq_gather_base_wb_z_u64`, and the returned aggregate form from LLVM intrinsics where element 0 is loaded data and element 1 is the updated base vector written back through the pointer argument. Dependencies are `arm_mve.h`, specialized LLVM intrinsics `llvm.arm.mve.vldr.gather.base.wb*`, and predicate conversion for the `_z_` masked form. Integration role: this file checks a nontrivial ABI pattern: a user-visible “writeback through pointer” API lowered as a tuple return plus explicit store of the updated base vector. Risks: writeback semantics are easy to miscompile because both memory side effects and return values matter; constants like `0x50`, `0x40`, and `0x290` are part of the signature contract under test. Study note: unlike plain load tests, these functions show how Clang models MVE intrinsics that conceptually mutate an input register operand.
