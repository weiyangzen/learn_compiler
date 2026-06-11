# Research: sources/llvm-project/clang/test/CodeGen/builtins-hexagon-circ.c

Source group: `group-005756-ae7952c4e143`
Grouped report: `Docs/researches/groups/group-005756-ae7952c4e143_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-hexagon-circ.c`
Purpose: Hexagon CodeGen test for circular-addressing load/store builtins.

Important symbols/configuration: `REQUIRES: hexagon-registered-target`; `RUN` uses `-triple hexagon-unknown-elf -target-cpu hexagonv60`. Functions `test1` through `test22` cover `L2.load*` and `S2.store*` builtin families in both `.pci` and `.pcr` forms.

Dependencies: Hexagon target registration, Clang Hexagon builtin definitions, and LLVM Hexagon intrinsics such as `@llvm.hexagon.L2.loadrub.pci` and `@llvm.hexagon.S2.storeri.pcr`.

Integration role: Verifies that pointer-updating circular buffer builtins lower to the correct Hexagon intrinsic variant for element width, signedness, and addressing mode. The source also exercises passing the base pointer by address (`&base`), which is part of the builtin ABI surface.

Risks: Checks only intrinsic selection, not whether pointer post-increment/post-circular-update behavior is preserved exactly in IR. The tests also do not probe edge cases for `mod`, `start`, or alignment.

Study notes: The pattern difference is mostly in the builtin suffix: `.pci` versions take an explicit increment size argument, while `.pcr` versions do not in the source shown. Signed/unsigned return types drive distinct intrinsics (`loadrb` vs `loadrub`, `loadrh` vs `loadruh`).
