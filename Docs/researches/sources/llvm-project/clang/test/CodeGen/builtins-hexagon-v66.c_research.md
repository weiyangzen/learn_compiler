# Research: sources/llvm-project/clang/test/CodeGen/builtins-hexagon-v66.c

Source group: `group-005756-ae7952c4e143`
Grouped report: `Docs/researches/groups/group-005756-ae7952c4e143_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-hexagon-v66.c`
Purpose: Hexagon v66 CodeGen regression test for both scalar and 64-byte HVX builtins.

Important symbols/configuration: `RUN` uses `-target-cpu hexagonv66 -target-feature +hvxv66 -target-feature +hvx-length64b`; typedefs `HEXAGON_VecPred64`, `HEXAGON_Vect512`, `HEXAGON_Vect1024`. `test1`-`test4` cover scalar builtins (`M2.mnaci`, `F2.dfadd`, `F2.dfsub`, `S2.mask`); `test5`-`test10` mirror the HVX carry/rotate/saturate/asr tests without the `_128B` suffix.

Dependencies: Hexagon v66 builtin inventory, HVX 64B intrinsic names, and predicate lowering to `<64 x i1>`.

Integration role: Acts as the non-128B counterpart to the previous file. It ensures that the same logical operations select the correct width-specific intrinsic families when `hvx-length64b` is active.

Risks: Narrow feature slice; most of v66 is not covered here. The test confirms intrinsic naming and typing, not result packing or memory side effects.

Study notes: Comparing this file with the `-128B` variant is useful for understanding LLVM’s width-specific overloading conventions: the intrinsic names drop the `.128B` suffix, and vector lane counts halve accordingly.
