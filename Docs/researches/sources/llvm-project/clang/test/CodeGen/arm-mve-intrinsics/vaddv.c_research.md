# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vaddv.c

Source group: `group-005742-d8fdda536ec5`
Grouped report: `Docs/researches/groups/group-005742-d8fdda536ec5_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vaddv.c`
Purpose: covers horizontal reductions and widening reductions: `vaddvq`, accumulating `vaddvaq`, widening `vaddlvq`, widening-accumulate `vaddlvaq`, and all corresponding predicated `_p` forms. Configuration differs slightly by using `+mve` instead of `+mve.fp`, which matches the integer-only coverage here; `mem2reg` is enough because the checks focus on scalar reduction intrinsics and follow-up scalar adds. Dependencies are `<arm_mve.h>`, `llvm.arm.mve.addv.*`, `addlv.*`, and `pred.i2v.*`; signedness is passed via mode flag, and accumulate forms are modeled as intrinsic reduction followed by a scalar `add` in IR. Integration role: these tests define how Clang lowers MVE vector-to-scalar reductions, especially the distinction between same-width and widening reductions. Risks/study notes: the file is useful for understanding that accumulation forms do not get a separate “accumulate” intrinsic here; instead, the reduction intrinsic returns a scalar that is then added in ordinary IR.
