# Research: sources/llvm-project/clang/test/Driver/arm-mfpu.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-mfpu.c`
Purpose: large matrix test for `-mfpu`, `-mfloat-abi`, default ABI/feature states, Android defaults, `mfpu=none`, Armv8 crypto FPUs, and MVE interactions. Important configuration is the emitted `-target-feature` set (`vfp*`, `fp-armv8*`, `neon`, `sha2`, `aes`, `fpregs`, `mve`, `mve.fp`); integration role: this is the core regression net for ARM floating-point/NEON feature resolution; risks/study: many checks depend on exact disable cascades and the distinction between soft-float and soft-float-abi.
