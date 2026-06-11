# Research: sources/llvm-project/clang/test/CodeGen/arm-bf16-dotprod-intrinsics.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-bf16-dotprod-intrinsics.c`
Purpose: covers bf16 dot-product and matrix-multiply intrinsics lowering. Important symbols are `vbfdot*`, `vbfmmlaq_f32`, `vbfmlalbq_f32`, `vbfmlaltq_f32`, and their `lane`/`laneq` forms; the expected IR calls `llvm.arm.neon.bfdot`, `bfmmla`, `bfmlalb`, and `bfmlalt`, with lane forms expanded via `extractelement`, `shufflevector`, and replicated bf16 vectors. Integration is through `<arm_neon.h>` and ARM NEON intrinsics; risk is mostly in constant-lane replication and keeping wrapper lowering stable across ABI modes.
