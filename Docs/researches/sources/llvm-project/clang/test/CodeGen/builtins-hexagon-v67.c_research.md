# Research: sources/llvm-project/clang/test/CodeGen/builtins-hexagon-v67.c

Source group: `group-005756-ae7952c4e143`
Grouped report: `Docs/researches/groups/group-005756-ae7952c4e143_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-hexagon-v67.c`
Purpose: Small Hexagon v67 builtin mapping test for newly available scalar FP and `M7` ops.

Important symbols/configuration: One `RUN` line for `-target-cpu hexagonv67`. Functions `t1`-`t8` cover `F2.dfmpylh`, `F2.dfmpyhh`, `F2.dfmax`, `F2.dfmin`, `F2.dfmpyfix`, `F2.dfmpyll`, plus `M7.vdmpy` and `M7.vdmpy.acc`.

Dependencies: Clang builtin declarations for v67 and corresponding LLVM Hexagon intrinsics.

Integration role: Minimal smoke coverage that these builtins are recognized and lower correctly even without the separate `+audio` test context.

Risks: Very small scope and no vector/HVX interaction. Because it checks only one call per builtin, it will not catch ABI issues beyond basic signature mapping.

Study notes: This file complements the audio test by showing `M7.vdmpy` is available in the general v67 builtin surface, while most audio-heavy `M7` forms live in the dedicated feature test.
