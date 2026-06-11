# Research: sources/llvm-project/clang/test/Driver/arm-features.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-features.c`
Purpose: exercises explicit ARM extension toggles like `crc`, `crypto`, `dsp`, `sha2`, `aes`, `dotprod`, `bf16`, `i8mm`, and `nosimd`, including dependency propagation to `+neon` and disabling of dependent features. Integration role: validates driver-side feature normalization between `-mcpu` and `-march`; risk is that some warnings and final feature states depend on architecture support tables and dependency resolution order.
