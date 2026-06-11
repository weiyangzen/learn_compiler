# Research: sources/llvm-project/clang/test/Driver/arm-no-float-regs.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-no-float-regs.c`
Purpose: checks warnings when `-mfloat-abi=hard` or `-mhard-float` is requested on CPUs without FP registers, plus cases where warnings must not appear. Study note: it distinguishes explicit user requests from implied hard-float defaults.
