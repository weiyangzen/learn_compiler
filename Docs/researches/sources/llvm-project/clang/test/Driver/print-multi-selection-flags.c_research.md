# Research: sources/llvm-project/clang/test/Driver/print-multi-selection-flags.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-multi-selection-flags.c`
Purpose: large matrix test for `-print-multi-flags-experimental`. Important symbols/configuration include `-multi-lib-config=...yaml`, target normalization, inferred `-mabi/-mfpu/-march`, branch protection, alignment flags, endianness, shadow-call-stack, RISC-V ISA canonicalization, passthrough `-fmultilib-flag`, ROPI/RWPI/PIC mode, and optimization-size flags. Integration role: this is a central regression suite for driver-side multilib-selection flag synthesis across ARM/AArch64/RISC-V. Risk/study note: very broad scope makes it a likely failure surface when target defaults or canonicalization rules change.
