# Research: sources/llvm-project/clang/test/Driver/mips-features.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mips-features.c`
Purpose: exhaustive MIPS feature-option suite covering `abicalls`, gp optimization and related small-data knobs, ISA mode toggles, DSP/MSA/MT/fpxx/fp64/nan/abs, compact branches, xgot, `ldc1/sdc1`, zero-division checks, `-G`, long calls, indirect-jump hazard, CRC/virt/ginv, relax-pic-calls, and strict-align aliases. Integration role: primary driver policy test for MIPS feature toggles and warning behavior. Risk: many options interact with ABI/PIC state, so precedence and implicit-default handling are the main study points.
