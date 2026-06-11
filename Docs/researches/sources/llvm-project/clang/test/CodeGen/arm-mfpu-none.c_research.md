# Research: sources/llvm-project/clang/test/CodeGen/arm-mfpu-none.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mfpu-none.c`
Purpose: assembly smoke test for `-mfpu=none` on Cortex-M4. Even though the function computes on `float`, the generated assembly must avoid `s` registers entirely. Integration role is backend instruction-selection restraint; risk is accidental VFP use on soft-float-only configurations.
