# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmovl.c

Source group: `group-005745-1aa909b145ef`
Grouped report: `Docs/researches/groups/group-005745-1aa909b145ef_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmovl.c`
- Purpose: Verifies widening move intrinsics that select bottom/top lanes and sign- or zero-extend them, with normal, masked-merge (`_m`), and masked-undef (`_x`) forms.
- Important symbols/config: `vmovlbq_*`, `vmovltq_*`; predicated lowering goes through `llvm.arm.mve.vmovl.predicated.*` with two integer mode flags: signedness and bottom/top selection.
- Dependencies: `<arm_mve.h>`, `+mve` only, not `+mve.fp`; `mem2reg`.
- Integration role: Checks that unpredicated forms are optimized into pure LLVM vector IR (`shufflevector` + `sext`/`zext`) rather than MVE-specific intrinsics, while predicated forms remain explicit MVE intrinsics.
- Risks: Mask semantics differ between `_m` and `_x` forms by inactive value (`inactive` vs `undef`), so subtle regressions could still pass if only lane selection is inspected.
- Study notes: Bottom forms pick even-indexed lanes; top forms pick odd-indexed lanes. Predication width follows the widened result length, not the original source lane count.
