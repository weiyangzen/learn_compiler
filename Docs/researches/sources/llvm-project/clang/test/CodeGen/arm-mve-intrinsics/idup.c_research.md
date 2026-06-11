# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/idup.c

Source group: `group-005741-c7660812f84d`
Grouped report: `Docs/researches/groups/group-005741-c7660812f84d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/idup.c`
This is a broad CodeGen test for MVE integer sequence-generation intrinsics: `vidupq`, `vddupq`, `viwdupq`, and `vdwdupq`, including plain, writeback (`_wb_`), merge-predicated (`_m_`), and “x” predicated (`_x_`) forms. The target is `+mve` rather than `+mve.fp`, and IR is only normalized with `mem2reg`, which matters because the expected IR still exposes explicit loads/stores for pointer writeback variants.

Important symbols follow a regular matrix: `_n_` forms pass scalar base/step values, `_wb_` forms take `uint32_t *a` and verify the updated scalar state is written back, `_m_` forms pass an `inactive` vector plus predicate, and `_x_` forms use `undef` inactive lanes in the checked predicated intrinsic call. The LLVM dependencies are explicit: `llvm.arm.mve.vidup.*`, `vddup.*`, `viwdup.*`, `vdwdup.*`, plus `.predicated.*` variants returning `{ vector, i32 }`. Writeback tests check both tuple elements: vector result and updated scalar cursor.

Integration role: this file validates how `<arm_mve.h>` sequence intrinsics are lowered, how pointer-based writeback APIs map onto IR loads/stores, and how predicates are converted with `llvm.arm.mve.pred.i2v.*`. Risks: the file is large and repetitive, so maintenance errors can hide in copied constants; checks are tightly coupled to the current tuple-return ABI and IR spelling. The tests also cover only unsigned vector element types here.

Study notes: this is a strong reference for MVE intrinsics that model stateful scalar progression. The most useful pattern to notice is that writeback is represented in IR as an explicit load, intrinsic returning `{vec, next}`, then store of the second component.
