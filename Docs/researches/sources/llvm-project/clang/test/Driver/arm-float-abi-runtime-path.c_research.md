# Research: sources/llvm-project/clang/test/Driver/arm-float-abi-runtime-path.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-float-abi-runtime-path.c`
Purpose: checks `-print-runtime-dir` selection for ARM float-ABI runtime directory layouts, including normalization of `armv7l` to `arm` and preservation of `armeb`. Integration role: guards runtime resource lookup logic rather than code generation; risk is target triple normalization drift.
