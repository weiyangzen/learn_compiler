# Research: sources/llvm-project/clang/test/Driver/arm-nofp-disabled-features.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-nofp-disabled-features.c`
Purpose: checks that `-mfloat-abi=soft`, `-mfpu=none`, or `+nofp` disable dependent features such as `dotprod`, `fp16fml`, `bf16`, `mve.fp`, and sometimes `fpregs`. Study note: the file is about negative dependency cleanup when FP capability is removed.
