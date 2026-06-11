# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vminaq.c

Source group: `group-005744-68c1c0dc6f6c`
Grouped report: `Docs/researches/groups/group-005744-68c1c0dc6f6c_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vminaq.c`
Purpose: covers “min absolute” integer intrinsics, symmetric to `vmaxaq.c`. Important symbols are `vminaq_*` and `vminaq_m_*`; the unpredicated checks build absolute values from signed inputs and then use unsigned `icmp ule` to select the smaller magnitude, while predicated forms call `llvm.arm.mve.vmina.predicated.*`. Dependencies are `arm_mve.h`, MVE predicate helpers, and `+mve.fp`. Integration role: it locks down the frontend contract for absolute-min operations and shows the same split between generic IR expansion and dedicated predicated intrinsic used by the absolute-max tests. Risks: type-level meaning is non-obvious because signed input produces unsigned output magnitude, so test names and signatures matter. Study note: studying this alongside `vmaxaq.c` shows exactly which compare opcode flips between max/min absolute families.
